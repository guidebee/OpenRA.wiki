# Red Alert Build Queue System

This document explains how the build queue system works in OpenRA's Red Alert modification, including how it differentiates between different factions.

## Overview of Build Queues

The build queue in Red Alert is a production system that allows players to construct buildings and train units. The game uses a classic RTS approach with separate queues for different production types, managed through the `ProductionQueue` trait and its specialized variants.

## Production Queue Types

Red Alert utilizes several types of production queues:

1. **Building Queue**: For constructing structures
2. **Defense Queue**: For building defensive structures
3. **Infantry Queue**: For training infantry units
4. **Vehicle Queue**: For producing vehicles
5. **Aircraft Queue**: For producing aircraft
6. **Ship Queue**: For producing naval vessels

Each queue operates independently, allowing players to produce different types of units simultaneously if they have the appropriate production structures.

## Queue Implementation Types

OpenRA's Red Alert mod uses several queue implementations:

1. **ClassicProductionQueue**: The standard production queue that allows one item to be produced at a time per queue instance.
2. **ClassicParallelProductionQueue**: Allows multiple items to be produced simultaneously, with a penalty applied to build times when producing the same unit type in parallel.

These implementations are defined in the player.yaml file, where each production queue is configured with its own settings like build speed modifiers, notification sounds, and faction restrictions.

## Faction Differences in Build Queues

### Main Factions: Allies vs Soviet

The two primary factions in Red Alert are Allies and Soviet. The build queue system differentiates between these factions primarily through prerequisites:

- **Soviet Structures and Units**: Use `~structures.soviet` or `~vehicles.soviet` prerequisites
- **Allied Structures and Units**: Use `~structures.allies` or `~vehicles.allies` prerequisites

These prerequisites control which faction can build specific structures or units. For example, the Soviet can build structures like:
- Tesla Coil (defensive structure)
- Flame Tower
- Radar Dome (intelligence)
- Airfield
- War Factory (vehicle production)

While the Allies can build:
- Pill Box (defensive structure)
- Gap Generator
- Radar Dome (intelligence)
- Airfield
- War Factory (vehicle production)

### Sub-Factions (Countries)

Red Alert features country-specific sub-factions that have special abilities and units:

#### Allied Countries:
1. **England**
   - Special Units: British Spy, Mobile Gap Generator
   - Specializes in counterintelligence operations

2. **France**
   - Special Ability: Can build fake structures
   - Special Unit: Phase Transport
   - Specializes in deception

3. **Germany**
   - Special Ability: Advanced Chronoshift
   - Special Unit: Chrono Tank
   - Specializes in chronoshift technology

#### Soviet Countries:
1. **Russia**
   - Special Units: Tesla Tank, Shock Trooper
   - Specializes in Tesla weapons technology

2. **Ukraine**
   - Special Ability: Parabombs
   - Special Unit: Demolition Truck
   - Specializes in demolition and explosive power

## Technical Implementation

The technical implementation of faction-specific units and structures is handled through prerequisites. The prerequisite system works with tokens that are defined for each player. For example:

```yaml
Prerequisites: dome, ~structures.soviet, ~techlevel.medium
```

This means that to build this structure, the player needs:
1. A radar dome (`dome`)
2. To be playing as the Soviet faction (`~structures.soviet`)
3. To have reached medium tech level (`~techlevel.medium`)

In some cases, there are also negative prerequisites to exclude specific sub-factions:

```yaml
Prerequisites: dome, ~structures.soviet, ~techlevel.medium, ~!structures.ukraine
```

This means the structure can be built by all Soviet countries EXCEPT Ukraine.

## Build Speed and Parallel Production

The build queue system also features mechanics for speeding up production:

1. **Multiple Production Buildings**: Building multiple of the same production structure (like War Factories) decreases production time for vehicles.

2. **Parallel Production Penalty**: When producing multiple of the same unit simultaneously, a penalty is applied to build times based on the `BuildTimeSpeedReduction` or `ParallelPenaltyBuildTimeMultipliers` values.

## Queue Management

The build queue system offers several management features:

1. **Cancellation**: Players can cancel queued items to receive a refund
2. **Pausing**: Production can be paused (put on hold)
3. **Primary Building Selection**: Players can designate primary buildings where newly produced units will exit
4. **Rally Points**: Production structures can set rally points for newly produced units

## Conclusion

The build queue system in OpenRA's Red Alert is a sophisticated implementation that differentiates between factions and sub-factions through prerequisites. It allows for faction-specific units and structures while maintaining balanced gameplay. The system's flexibility enables each faction to have a unique playstyle and strategic options, making Red Alert a classic in the RTS genre.
