# OpenRA AI System Design: ModularBot@NormalAI Example

This document explains in detail how AI players work in OpenRA, focusing on the `ModularBot@NormalAI` configuration from the RA mod. It covers the ModularBot architecture, all relevant BotModules, and the flow of decision-making and order execution.

---

## 1. Overview: ModularBot Architecture

OpenRA's AI is modular. Each AI player is an instance of `ModularBot`, which acts as the main controller. The ModularBot activates a set of BotModules based on its type (e.g., "normal") and the conditions defined in the YAML rules.

**Key Concepts:**
- **ModularBot**: The main AI controller for a player.
- **BotModules**: Plug-in components that handle specific aspects of AI behavior (building, unit production, squad management, etc.).
- **Conditions**: Enable or disable BotModules for each AI type.

---

## 2. ModularBot@NormalAI Configuration

From `ai.yaml`:

```yaml
ModularBot@NormalAI:
  Name: bot-normal-ai.name
  Type: normal
```

- This defines a ModularBot of type "normal".
- The `GrantConditionOnBotOwner@normal` entry enables the `enable-normal-ai` condition for this bot.
- All BotModules with `RequiresCondition: enable-normal-ai` (or a logical OR including it) become active for this AI.

---

## 3. Active BotModules for NormalAI

### 3.1. SupportPowerBotModule
- **Purpose**: Decides when and where to use support powers (e.g., spy plane, paratroopers, parabombs, nuke).
- **Logic**: Uses "attractiveness" and "considerations" to evaluate targets and decide if a power should be used.

### 3.2. HarvesterBotModule
- **Purpose**: Manages harvesters and refineries for resource gathering.
- **Logic**: Ensures harvesters are collecting resources and returning them to refineries.

### 3.3. BaseBuilderBotModule@normal
- **Purpose**: Handles base construction and expansion.
- **Logic**: Decides what buildings to construct, where to place them, and manages power/resource thresholds.
- **Config**: Building limits, fractions, delays, and types are all set for the "normal" AI.

### 3.4. BuildingRepairBotModule
- **Purpose**: Manages repair of damaged buildings.

### 3.5. SquadManagerBotModule@normal
- **Purpose**: Organizes units into squads, assigns attack/defend orders, and manages squad composition.
- **Config**: Squad size, unit exclusions, air/naval unit types, protection priorities.

### 3.6. McvManagerBotModule
- **Purpose**: Manages MCVs (Mobile Construction Vehicles), including deployment and construction yard management.

### 3.7. UnitBuilderBotModule@normal
- **Purpose**: Controls which units to build, how many, and enforces unit limits.
- **Config**: Unit build priorities and limits for the "normal" AI.

---

## 4. Decision and Order Flow

1. **Initialization**: ModularBot@NormalAI is created and the `enable-normal-ai` condition is set.
2. **Module Activation**: All BotModules with `RequiresCondition: enable-normal-ai` become active.
3. **Game Loop**:
    - Each tick, ModularBot calls the `BotTick` method on each active BotModule.
    - Each BotModule evaluates the current game state and decides if it needs to issue orders (e.g., build, move, attack, use power).
    - Orders are queued by the ModularBot and executed by the game engine.
4. **Continuous Evaluation**: The process repeats every tick, allowing the AI to adapt to changing game conditions.

---

## 5. Example Diagram

```
flowchart TD
    A[ModularBot@NormalAI] --> B1[SupportPowerBotModule]
    A --> B2[HarvesterBotModule]
    A --> B3[BaseBuilderBotModule@normal]
    A --> B4[BuildingRepairBotModule]
    A --> B5[SquadManagerBotModule@normal]
    A --> B6[McvManagerBotModule]
    A --> B7[UnitBuilderBotModule@normal]

    subgraph BotModules
        B1
        B2
        B3
        B4
        B5
        B6
        B7
    end

    B1 -- issues --> C[Orders]
    B2 -- issues --> C
    B3 -- issues --> C
    B4 -- issues --> C
    B5 -- issues --> C
    B6 -- issues --> C
    B7 -- issues --> C

    C -- executed by --> D[Game Engine]
    D -- updates --> E[Game State]
    E -- observed by --> A
```

---

## 6. Summary Table: BotModules for NormalAI

| BotModule                | Main Function                        | Example Orders Issued         |
|--------------------------|--------------------------------------|------------------------------|
| SupportPowerBotModule    | Use support powers                   | Use spy plane, paratroopers  |
| HarvesterBotModule       | Resource gathering                   | Move harvester, return ore   |
| BaseBuilderBotModule     | Build/expand base                    | Build barracks, refinery     |
| BuildingRepairBotModule  | Repair buildings                     | Repair structure             |
| SquadManagerBotModule    | Organize/command squads              | Attack, defend, regroup      |
| McvManagerBotModule      | Manage MCVs                          | Deploy MCV, build yard       |
| UnitBuilderBotModule     | Produce units                        | Build tank, infantry, etc.   |

---

## 7. How to Extend or Modify

- To make the AI smarter, add or enhance BotModules.
- To change strategy, adjust the YAML for build/unit priorities or add new modules.
- To integrate with external AI (e.g., LLM), expose the game state and order APIs corresponding to the above modules.

---

## 8. References

- `ai.yaml` (RA mod rules)
- `OpenRA.Mods.Common\Traits\Player\ModularBot.cs`
-