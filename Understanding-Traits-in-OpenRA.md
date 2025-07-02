# Understanding Traits in OpenRA

This document provides an in-depth explanation of how the trait system works in OpenRA, using infantry units as a practical example. We'll cover how traits are structured, core infantry traits, the order processing system, and how replays work.

## Table of Contents

1. [Traits System Overview](#traits-system-overview)
2. [Actor Structure](#actor-structure)
3. [Core Infantry Traits](#core-infantry-traits)
   - [Movement](#movement)
   - [Attack](#attack)
   - [Rendering](#rendering)
4. [Orders System](#orders-system)
   - [Order Creation](#order-creation)
   - [Order Processing](#order-processing)
   - [Order Execution](#order-execution)
5. [Local vs Remote Actors](#local-vs-remote-actors)
6. [Replays System](#replays-system)
7. [Examples](#examples)

## Traits System Overview

OpenRA uses a composition-based architecture where game entities (called "actors") are composed of multiple "traits". Each trait provides specific functionality to an actor, such as movement, combat abilities, or visual representation.

Key characteristics of the trait system:

- **Modular Design**: Each trait encapsulates a specific behavior or feature
- **Dependency Management**: Traits can depend on other traits and be initialized in the correct order
- **Conditional Activation**: Traits can be enabled/disabled based on conditions
- **Interface-Based**: Traits implement interfaces like `ITick`, `IRender`, `INotifyDamage`, etc.

Traits in OpenRA are defined as C# classes that implement various interfaces. These interfaces determine when and how the trait's methods are called by the game engine.

## Actor Structure

An actor in OpenRA is essentially a container for traits. The `Actor` class manages:

- Initialization and ordering of traits
- Forwarding game loop events to appropriate traits
- Maintaining actor state (position, health, etc.)
- Resolving orders sent to the actor

Actors are defined in YAML files that specify which traits they have and how those traits are configured. For example, here's a simplified representation of the DOG actor from the RA mod:

```yaml
DOG:
	Inherits: ^Soldier
	Tooltip:
		Name: Attack Dog
	Health:
		HP: 12000
	Mobile:
		Speed: 99
	RevealsShroud:
		Range: 5c0
	Armament:
		Weapon: DogJaw
	AttackLeap:
		Voice: Attack
	WithInfantryBody:
		DefaultAttackSequence: attack
```

## Core Infantry Traits

Infantry units in OpenRA typically have several common traits that provide essential functionality. Let's examine the most important ones:

### Movement

The primary trait for infantry movement is `Mobile`, which implements several interfaces:

```csharp
public class Mobile : PausableConditionalTrait<MobileInfo>, IIssueOrder, IResolveOrder, IOrderVoice,
    IPositionable, IMove, ITick, ICreationActivity, IFacing, IDeathActorInitModifier,
    INotifyAddedToWorld, INotifyRemovedFromWorld, INotifyBlockingMove,
    IActorPreviewInitModifier, INotifyBecomingIdle
{
    // Implementation...
}
```

Key aspects of the `Mobile` trait:

- **Position Management**: Handles actor position in the game world
- **Path Finding**: Calculates paths around obstacles
- **Movement Physics**: Controls speed, turning, etc.
- **Terrain Interaction**: Determines which terrain is passable

The `Mobile` trait processes movement orders by:
1. Calculating a path to the destination
2. Creating a sequence of activities to follow the path
3. Executing those activities frame-by-frame

### Attack

Infantry attack behavior is provided by several interrelated traits:

- `AttackBase`: Base class for attack traits
- `AttackFollow`: Makes the actor follow and attack a target
- `AttackLeap`: For melee attackers that leap at their targets (like dogs)

These traits work with `Armament` traits that define the weapons an actor can use:

```csharp
public abstract class AttackBase : PausableConditionalTrait<AttackBaseInfo>, ITick, IIssueOrder,
    IResolveOrder, IOrderVoice, ISync, INotifyCreated, INotifyOwnerChanged, INotifyBurstComplete
{
    // Implementation...
}
```

The attack system works as follows:

1. When an attack order is received, `AttackBase.ResolveOrder` is called
2. This creates an attack activity and adds it to the actor's activity queue
3. During execution, the attack trait coordinates with `Armament` to fire weapons
4. Target tracking, range calculations, and attack timing are all managed by these traits

### Rendering

Infantry rendering is primarily handled by `WithInfantryBody`, which manages the unit's visual appearance:

```csharp
public class WithInfantryBody : ConditionalTrait<WithInfantryBodyInfo>, ITick, INotifyAttack,
    INotifyIdle, INotifyDamage, INotifyCreated, INotifyReload, INotifyRestockAmmo,
    INotifyBecomingIdle, INotifyCenterPositionChanged
{
    // Implementation...
}
```

This trait:
- Selects appropriate animation sequences based on the unit's state (idle, moving, attacking)
- Handles death animations
- Manages facing (direction the unit is looking)
- Handles special states like crouching or prone

## Orders System

Orders are the primary mechanism for telling actors what to do in OpenRA. An order consists of:

- An order string (e.g., "Move", "Attack", "Stop")
- A target (position, actor, or terrain)
- Flags (queued, immediate, etc.)
- Additional data (extra actors, location, etc.)

### Order Creation

Orders typically originate from:

1. **Player Input**: When a player clicks on the map or uses a hotkey
2. **AI**: When the AI makes decisions
3. **Scripting**: When triggered by map scripts

Here's how an order is created and issued:

```csharp
// Creating a move order
var target = Target.FromCell(world, new CPos(10, 10));
var moveOrder = new Order("Move", selectedActor, target, queued: false);

// Issuing the order through OrderManager
orderManager.IssueOrder(moveOrder);
```

### Order Processing

The `OrderManager` class is responsible for processing orders:

1. Orders are collected and serialized
2. For network games, orders are sent to the server
3. The server broadcasts orders to all clients
4. Each client's `OrderManager` receives and queues the orders
5. Orders are processed in lockstep on all clients to maintain synchronization

```csharp
public class OrderManager : IDisposable
{
    // Local orders waiting to be sent
    readonly List<Order> localOrders = new();
    readonly List<Order> localImmediateOrders = new();

    // Orders received from network ready to process
    readonly Dictionary<int, Queue<(int Frame, OrderPacket Orders)>> pendingOrders = new();

    // Methods for handling orders
    public void IssueOrder(Order order) { /*...*/ }
    public void ReceiveOrders(int clientId, (int Frame, OrderPacket Orders) orders) { /*...*/ }
    void ProcessOrders() { /*...*/ }
    // ...
}
```

### Order Execution

When an order is processed, it's passed to the appropriate actor:

1. `UnitOrders.ProcessOrder` determines what to do with the order
2. For actor-targeted orders, it calls `ResolveOrder` on the actor
3. The actor routes the order to traits that implement `IResolveOrder`
4. Those traits create appropriate activities and add them to the actor's activity queue

Activities are the tasks that actors perform to execute orders. An activity might be:
- Moving to a location
- Attacking a target
- Constructing a building
- Harvesting resources

## Local vs Remote Actors

OpenRA distinguishes between local and remote actors when it comes to execution:

### Local Actors

- Actors controlled by the local player
- Full execution of all traits and activities
- Complete behavior logic runs locally

### Remote Actors

- Actors controlled by other players or AI
- Most behavioral traits still run locally (for prediction)
- But key actions are driven by network orders
- Some trait interfaces (like `IRemote`) can differentiate behavior based on ownership

The main differences are:

1. **Order Generation**: Local actors generate orders when players interact with them, remote actors don't
2. **Activity Prediction**: Remote actors run most activities locally for smooth animation, but authoritative decisions come from network orders
3. **Sync Checking**: The game constantly verifies that all clients have the same game state for all actors

## Replays System

Replays in OpenRA work by recording all orders issued during a game:

1. **Recording**: During gameplay, all orders are saved to a file
2. **Playback**: When watching a replay, orders are read from the file and fed into the `OrderManager`
3. **Determinism**: Since the game is deterministic, replaying the same orders produces the same result

The replay system uses the following components:

```csharp
public class ReplayRecorder
{
    // Records orders to a file
    public void Receive(int clientID, byte[] data) { /*...*/ }
}

public class ReplayConnection : IConnection
{
    // Reads orders from a replay file
    void IConnection.Receive(OrderManager orderManager) { /*...*/ }
}
```

Key aspects of the replay system:

- Replays store only the orders, not the resulting game state
- The game must be deterministic - same orders must produce same results
- Sync hashes verify that the replay stays in sync with the original game
- Metadata in the replay file contains information about players, map, etc.

## Examples

Let's look at a concrete example of how infantry traits work together:

### Example: Dog Actor

The attack dog in Red Alert has the following traits:

```yaml
DOG:
	Inherits: ^Soldier
	Tooltip:
		Name: Attack Dog
	Health:
		HP: 12000
	Mobile:
		Speed: 99
	RevealsShroud:
		Range: 5c0
	Armament:
		Weapon: DogJaw
	AttackLeap:
		Voice: Attack
	WithInfantryBody:
		DefaultAttackSequence: attack
```

When a player orders a dog to attack an enemy:

1. An `Attack` order is created with the enemy as the target
2. The order is processed by the `OrderManager`
3. The dog's `AttackLeap` trait (which implements `IResolveOrder`) handles the order
4. It creates an `Attack` activity and adds it to the activity queue
5. During execution, the dog moves toward the target using the `Mobile` trait
6. When in range, the `AttackLeap` trait coordinates with `Armament` to attack
7. The `WithInfantryBody` trait plays the appropriate attack animation

This is a simplified overview - in reality, many other traits are involved (sound, visibility, etc.), but it illustrates how the trait system works together to create complex behaviors from simple, modular components.

### Example: The Base Soldier

Most infantry inherit from a base definition that provides common traits:

```yaml
^Soldier:
	Inherits@1: ^ExistsInWorld
	Inherits@2: ^SpriteActor
	Inherits@3: ^GainsExperience
	Inherits@4: ^ChronoshiftableInfantry
	Huntable:
	Health:
	Armor:
		Type: None
	RevealsShroud:
		Range: 4c0
	Mobile:
		Locomotor: foot
	WithInfantryBody:
	AutoTarget:
	Sellable:
		Voice: Move
	Guardable:
		Voice: Move
	DeadBuildingState:
	ProximityCaptor:
		Types: Infantry
	-TakeCover:
	QuantizeFacingsFromSequence:
	DetectCloaked:
		Range: 3
```

This inheritance system allows for code reuse and consistency across different unit types while enabling specialization through trait configuration.

By understanding this trait system, you can better understand how OpenRA works and how to modify or extend its behavior through the creation of new traits or the reconfiguration of existing ones.
