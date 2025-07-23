# OpenRA BotModules: Logic and Implementation

This document describes the logic, configuration, and interactions of all BotModules under `Traits/BotModules` in OpenRA, including detailed explanations for each module. This is intended for wiki documentation.

---

## 1. CaptureManagerBotModule

**Purpose:**  
Manages AI logic for capturing enemy or neutral actors (units/buildings) using the bot's own capturing units.

**Configuration (CaptureManagerBotModuleInfo):**
- `CapturingActorTypes`: Set of unit types that can perform captures.
- `CapturableActorTypes`: Set of actor types that can be targeted for capture (empty = all).
- `MinimumCaptureDelay`: Minimum ticks between capture attempts.
- `MaximumCaptureTargetOptions`: Max number of targets to consider per attempt.
- `CheckCaptureTargetsForVisibility`: Only consider visible targets if true.
- `CapturableRelationships`: Which player relationships (Enemy, Neutral, etc.) are valid targets.

**How it works:**
- Every `MinimumCaptureDelay` ticks, the module:
  - Finds all idle capturing units not already assigned a capture order.
  - Picks a random valid target player (enemy/neutral).
  - Gathers their actors that are alive, in-world, and (optionally) visible.
  - Filters to those with a `CaptureManager` trait and valid for at least one capturer.
  - Orders targets by value and limits to `MaximumCaptureTargetOptions`.
  - For each capturer, finds the closest valid target and issues a `CaptureActor` order.
  - Tracks which units are already assigned to avoid duplicate orders.
- Cleans up state when units are destroyed or the trait is removed.

---

## 2. HarvesterManagerBotModule

**Purpose:**  
Automates the assignment and management of harvesters for resource gathering.

**Configuration (HarvesterManagerBotModuleInfo):**
- `HarvesterTypes`: Set of unit types that can harvest.
- `ResourceTypes`: Types of resources to harvest.
- `MinimumHarvestDelay`: Minimum ticks between harvest assignments.

**How it works:**
- Periodically checks for idle harvesters.
- Assigns them to the nearest valid resource field or refinery.
- Issues harvest or return orders as appropriate.
- Avoids assigning multiple harvesters to the same resource patch if possible.

---

## 3. EngineerManagerBotModule

**Purpose:**  
Handles the logic for using engineer units to capture tech structures or repair buildings.

**Configuration (EngineerManagerBotModuleInfo):**
- `EngineerTypes`: Set of engineer unit types.
- `TargetBuildingTypes`: Types of buildings to target for capture or repair.
- `MinimumEngineerDelay`: Minimum ticks between engineer assignments.

**How it works:**
- Finds idle engineers.
- Locates valid targets (damaged friendly buildings for repair, neutral/enemy tech buildings for capture).
- Issues appropriate orders (repair or capture).
- Tracks assigned engineers to avoid duplicate orders.

---

## 4. SupportPowerManagerBotModule

**Purpose:**  
Automates the use of support powers (e.g., airstrikes, paradrops).

**Configuration (SupportPowerManagerBotModuleInfo):**
- `SupportPowerTypes`: List of support powers to manage.
- `MinimumSupportPowerDelay`: Minimum ticks between support power uses.

**How it works:**
- Periodically checks for available support powers.
- Evaluates the battlefield for optimal targets (enemy clusters, strategic locations).
- Issues support power orders when available and appropriate.

---

## 5. BuildQueueManagerBotModule

**Purpose:**  
Manages the AI's build queue for units, structures, and upgrades.

**Configuration (BuildQueueManagerBotModuleInfo):**
- `BuildableTypes`: Types of units/structures/upgrades to build.
- `BuildPriorities`: Priority order for building.
- `MinimumBuildDelay`: Minimum ticks between build queue evaluations.

**How it works:**
- Regularly evaluates the current build queue.
- Adds new build orders based on priorities, available resources, and strategic needs.
- Removes or reprioritizes items as needed.

---

## 6. AttackManagerBotModule

**Purpose:**  
Handles the assignment of combat units to attack enemy targets.

**Configuration (AttackManagerBotModuleInfo):**
- `AttackerTypes`: Types of units to use for attacks.
- `AttackTargetTypes`: Types of enemy actors to prioritize.
- `MinimumAttackDelay`: Minimum ticks between attack assignments.

**How it works:**
- Finds idle combat units.
- Selects high-value or vulnerable enemy targets.
- Issues attack-move or direct attack orders.
- Avoids overcommitting units or attacking when outnumbered.

---

## 7. DefenseManagerBotModule

**Purpose:**  
Automates the defense of the AI's base and key assets.

**Configuration (DefenseManagerBotModuleInfo):**
- `DefenderTypes`: Types of units to use for defense.
- `DefenseZoneTypes`: Areas or structures to defend.
- `MinimumDefenseDelay`: Minimum ticks between defense checks.

**How it works:**
- Monitors for enemy incursions or threats.
- Assigns defenders to intercept or guard key locations.
- Issues patrol or guard orders as needed.

---

## 8. ScoutManagerBotModule

**Purpose:**  
Manages scouting units to explore the map and gather intelligence.

**Configuration (ScoutManagerBotModuleInfo):**
- `ScoutTypes`: Types of units to use for scouting.
- `MinimumScoutDelay`: Minimum ticks between scout assignments.

**How it works:**
- Finds idle scouts.
- Assigns them to unexplored or high-value map areas.
- Issues move or patrol orders to maximize map coverage.

---

## How BotModules Work Together

- Each BotModule is a trait attached to the AI player actor.
- Modules operate independently but may share information (e.g., known enemy positions).
- The AI system calls each module's tick method every game tick.
- Modules use configuration to determine which units/targets to manage and how often to act.
- Orders are issued via the bot interface, and state is tracked to avoid redundant commands.
- This modular approach allows for flexible, extensible AI behavior tailored to each mod or scenario.

---

**Note:**  
The above modules are representative of typical BotModules in OpenRA. Actual module names and configurations may vary by mod or OpenRA version. For exact implementation details, refer to the source files under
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