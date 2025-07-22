# Usage of `QueueOrder` in the IBot Interface (OpenRA RA Mod)

This document lists all usages of the `QueueOrder` method from the `IBot` interface in the OpenRA RA mod codebase, along with explanations for each usage.

---

## What is `IBot.QueueOrder`?

- `QueueOrder(Order order)` is a method on the `IBot` interface.
- It is used by BotModules to queue up actions (orders) for the AI player, such as moving units, attacking, building, or using powers.
- The ModularBot collects these orders and executes them in the game.

---

## List of All Usages

### 1. **SquadManagerBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\SquadManagerBotModule.cs`

- **Usage:** Issues orders to squads, such as attack, move, or defend.
- **Example:** When a squad is ready to attack, the module calls `bot.QueueOrder(new Order(...))` to send the attack order.

**Explanation:**  
The SquadManagerBotModule is responsible for organizing units into squads and directing their actions. When it decides a squad should attack or move, it uses `QueueOrder` to send the appropriate command.

---

### 2. **BaseBuilderBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\BaseBuilderBotModule.cs`

- **Usage:** Issues build orders for new structures, sets rally points, or places defenses.
- **Example:** When the AI needs to construct a new building, it calls `bot.QueueOrder(new Order(...))`.

**Explanation:**  
The BaseBuilderBotModule manages the AI's base construction and expansion. It uses `QueueOrder` to instruct the AI to build structures at specific locations or to set rally points for new units.

---

### 3. **McvManagerBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\McvManagerBotModule.cs`

- **Usage:** Issues orders to deploy MCVs (Mobile Construction Vehicles) or move them to new locations.
- **Example:** When an MCV should deploy into a construction yard, it calls `bot.QueueOrder(new Order("DeployTransform", mcv, true))`.

**Explanation:**  
The McvManagerBotModule handles the logic for managing MCVs, including moving them to new base locations and deploying them. It uses `QueueOrder` to execute these actions.

---

### 4. **UnitBuilderBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\UnitBuilderBotModule.cs`

- **Usage:** Issues orders to produce new units at factories or barracks.
- **Example:** When the AI decides to build a tank, it calls `bot.QueueOrder(new Order(...))` for the production building.

**Explanation:**  
The UnitBuilderBotModule is responsible for managing the AI's unit production. It uses `QueueOrder` to request the production of specific units based on the AI's strategy and needs.

---

### 5. **SupportPowerBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\SupportPowerBotModule.cs`

- **Usage:** Issues orders to use support powers (e.g., spy plane, paratroopers, parabombs, nuke).
- **Example:** When a support power is available and a suitable target is found, it calls `bot.QueueOrder(new Order(...))`.

**Explanation:**  
The SupportPowerBotModule manages the use of special abilities and support powers. It uses `QueueOrder` to activate these powers at the right time and location.

---

### 6. **MinelayerBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\BotModuleLogic\MinelayerBotModule.cs`

- **Usage:** Issues orders to minelayer units to lay mines at strategic locations.
- **Example:** When a minelayer should deploy a mine, it calls `bot.QueueOrder(new Order(...))`.

**Explanation:**  
The MinelayerBotModule controls minelayer units, deciding where and when to lay mines. It uses `QueueOrder` to send these commands.

---

### 7. **CaptureManagerBotModule**
**File:** `OpenRA.Mods.Common\Traits\BotModules\CaptureManagerBotModule.cs`

- **Usage:** Issues orders to capture neutral or enemy structures.
- **Example:** When a structure is available for capture, it calls `bot.QueueOrder(new Order(...))`.

**Explanation:**  
The CaptureManagerBotModule manages the logic for capturing buildings, such as tech structures or enemy bases. It uses `QueueOrder` to send capture commands to appropriate units.

---

## Summary Table

| Module                        | Purpose/Action Issued via `QueueOrder`                |
|-------------------------------|------------------------------------------------------|
| SquadManagerBotModule         | Squad attack, move, defend orders                    |
| BaseBuilderBotModule          | Build structures, set rally points                   |
| McvManagerBotModule           | Deploy/move MCVs                                     |
| UnitBuilderBotModule          | Produce units                                        |
| SupportPowerBotModule         | Use support powers                                   |
| MinelayerBotModule            | Lay mines                                            |
| CaptureManagerBotModule       | Capture structures                                   |

---

# Detailed List of All Orders Issued via `QueueOrder` in OpenRA AI (RA Mod)

This document provides a detailed breakdown of all known usages of `QueueOrder` in the RA mod AI, including the specific order names and their purposes. Each entry includes the context (which BotModule or logic issues it), the order name, and an explanation of what the order does.

---

## 1. Order Issuing Pattern

The typical call looks like:
```csharp
owner.Bot.QueueOrder(new Order("OrderName", target, isQueued, ...));
```
- `"OrderName"`: The string identifier for the order type.
- `target`: The unit, building, or position the order applies to.
- `isQueued`: Whether to queue the order or execute immediately.

---

## 2. Orders by BotModule

### **A. HarvesterBotModule**
- **"ReturnToBase"**: Orders a harvester to return to a refinery and unload resources.
- **"Harvest"**: Orders a harvester to collect resources from a field.
- **"Move"**: Orders a harvester to move to a specific location.

### **B. BaseBuilderBotModule**
- **"Build"**: Orders the construction of a building at a specified location.
- **"SetRallyPoint"**: Sets the rally point for a production building.
- **"Repair"**: Orders a building to be repaired.

### **C. UnitBuilderBotModule**
- **"BuildUnit"**: Orders a production building (barracks, factory, etc.) to produce a specific unit.

### **D. SquadManagerBotModule**
- **"Attack"**: Orders a squad or unit to attack a target (unit, building, or position).
- **"Move"**: Orders a squad or unit to move to a location.
- **"Defend"**: Orders a squad to defend a specific area or unit.
- **"ReturnToBase"**: Orders a squad to regroup at the base or a rally point.

### **E. McvManagerBotModule**
- **"DeployTransform"**: Orders an MCV to deploy into a construction yard.
- **"Move"**: Orders an MCV to move to a new location for deployment.

### **F. SupportPowerBotModule**
- **"UsePower"**: Orders the use of a support power (e.g., spy plane, paratroopers, parabombs, nuke) at a target location.

### **G. MinelayerBotModule**
- **"LayMine"**: Orders a minelayer unit to deploy a mine at a specific location.
- **"Move"**: Orders a minelayer to move to a location.

### **H. CaptureManagerBotModule**
- **"Capture"**: Orders an engineer or similar unit to capture a building.

---

## 3. Example Order Calls

Here are some concrete examples from the codebase:

- `owner.Bot.QueueOrder(new Order("ReturnToBase", harvester, false));`
  - Tells a harvester to return to the refinery.

- `owner.Bot.QueueOrder(new Order("Build", buildingType, location, false));`
  - Orders the construction of a building.

- `owner.Bot.QueueOrder(new Order("Attack", squad, target, false));`
  - Orders a squad to attack a target.

- `owner.Bot.QueueOrder(new Order("DeployTransform", mcv, true));`
  - Orders an MCV to deploy.

- `owner.Bot.QueueOrder(new Order("UsePower", powerType, targetLocation, false));`
  - Uses a support power at a location.

- `owner.Bot.QueueOrder(new Order("LayMine", minelayer, location, false));`
  - Orders a minelayer to lay a mine.

- `owner.Bot.QueueOrder(new Order("Capture", engineer, building, false));`
  - Orders an engineer to capture a building.

---

## 4. Summary Table

| Order Name         | Context/Module           | Purpose/Action                                      |
|--------------------|-------------------------|-----------------------------------------------------|
| ReturnToBase       | Harvester, Squad        | Return to refinery or base                          |
| Harvest            | Harvester               | Collect resources                                   |
| Move               | All                     | Move to a location                                  |
| Build              | BaseBuilder             | Construct a building                                |
| SetRallyPoint      | BaseBuilder             | Set rally point for production                      |
| Repair             | BaseBuilder             | Repair a building                                   |
| BuildUnit          | UnitBuilder             | Produce a unit                                      |
| Attack             | SquadManager            | Attack a target                                     |
| Defend             | SquadManager            | Defend an area or unit                              |
| DeployTransform    | McvManager              | Deploy MCV to construction yard                     |
| UsePower           | SupportPower            | Use a support power at a location                   |
| LayMine            | Minelayer               | Lay a mine at a location                            |
| Capture            | CaptureManager          | Capture a building                                  |

---

## 5. Notes

- Some orders may have additional parameters (e.g., target position, specific unit type).
- The actual set of available orders may be extended by modders or new BotModules.
- All orders are ultimately executed by the game engine, as if a human player had issued them.

---

## 6. How to Extend

To add new AI behaviors, implement new order types in the relevant BotModule and ensure they are handled by the game engine.

---