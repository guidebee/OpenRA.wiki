# OpenRA BotModules: Logic and Implementation

This page documents the logic, configuration, and interactions of BotModules under `Traits/BotModules` in OpenRA, focusing on the actual implementation of `CaptureManagerBotModule` and including a section on squad logic as used by AI modules.

---

## 1. CaptureManagerBotModule

**Purpose:**  
Automates the AI's logic for capturing enemy or neutral actors (units/buildings) using the bot's own capturing units.

### Configuration (`CaptureManagerBotModuleInfo`)

- **`CapturingActorTypes`**: Set of unit types that can perform captures (via the `Captures` trait). Leave empty to disable capturing.
- **`CapturableActorTypes`**: Set of actor types that can be targeted for capturing. Leave empty to include all actors.
- **`MinimumCaptureDelay`**: Minimum ticks between capture attempts (default: 375).
- **`MaximumCaptureTargetOptions`**: Max number of targets to consider per attempt (default: 10, minimum: 1).
- **`CheckCaptureTargetsForVisibility`**: If true, only visible targets are considered.
- **`CapturableRelationships`**: Which player relationships (Enemy, Neutral, etc.) are valid for targeting.

### Implementation Details

- **Initialization**:  
  - Sets up references to the world and player.
  - Builds an index of all the bot's actors that match `CapturingActorTypes` and have the `CapturesInfo` trait.
  - Randomizes the initial delay to stagger AI actions.

- **Tick Logic (`IBotTick.BotTick`)**:  
  - Every tick, decrements the delay counter.
  - When the delay reaches zero, resets it and calls `QueueCaptureOrders`.

- **Order Assignment (`QueueCaptureOrders`)**:  
  - Skips if capturing is disabled or the player has already won/lost.
  - Removes capturers that are dead, not in the world, or no longer idle from the active list.
  - Finds all idle capturing units not already assigned a capture order.
  - Picks a random valid target player (enemy/neutral).
  - Gathers their actors that are alive, in-world, and (optionally) visible.
  - Filters to those with a `CaptureManager` trait and valid for at least one capturer.
  - Orders targets by value and limits to `MaximumCaptureTargetOptions`.
  - If `CapturableActorTypes` is set, further filters targets by type.
  - For each capturer, finds the closest valid target (with a path).
  - Issues a `CaptureActor` order and marks the capturer as active.

- **Cleanup**:  
  - When a capturer is destroyed or otherwise becomes invalid, it is removed from the active list.
  - The actor index is disposed of when the trait is removed.

### How It Works Together

- The module ensures only the responsible AI manages its own units and only targets actors owned by players with the specified relationship.
- The logic is modular and configurable, allowing for flexible AI behavior per mod or scenario.

---

## 2. Squads Logic in BotModules

**Purpose:**  
Squads (sometimes called "groups" or "platoons") are used by AI modules to coordinate multiple units for tasks such as attacking, defending, or scouting. This allows the AI to act in a more organized and strategic manner.

### Typical Squad Management Workflow

1. **Squad Formation**:  
   - The AI groups units of similar type or role (e.g., tanks, infantry) into squads.
   - Squads may be formed dynamically based on available units and current needs.

2. **Assignment**:  
   - Each squad is assigned a task (e.g., attack a target, defend an area, scout).
   - The AI ensures squads are not over- or under-assigned.

3. **Order Issuing**:  
   - Orders are issued to the entire squad, ensuring coordinated movement and action.
   - The AI may reassign squads as the situation changes (e.g., if a squad is wiped out or a new threat appears).

4. **Tracking and Cleanup**:  
   - The AI tracks which units are in which squad and their current status.
   - When units are destroyed or become idle, they are removed from their squad or reassigned.

### Example (Pseudocode)

```csharp
// Pseudocode for squad assignment
foreach (var unit in availableUnits)
{
    if (unit is idle and not in a squad)
        assign unit to a new or existing squad;
}

foreach (var squad in squads)
{
    if (squad needs a new task)
        assign task based on AI priorities;
    issue orders to all units in squad;
}