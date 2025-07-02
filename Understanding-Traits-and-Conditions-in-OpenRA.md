# Understanding Traits and Conditions in OpenRA

## Traits in OpenRA

Traits are the core building blocks of actors in OpenRA. Each trait defines a specific behavior or functionality for an actor (unit, building, etc.). The modular trait system allows actors to combine multiple behaviors to create complex game mechanics.

### Key Concepts of Traits

1. **Modularity**: Each trait handles a specific aspect of an actor's behavior.
2. **Composition**: Actors are composed of multiple traits that work together.
3. **Inheritance**: Traits can inherit from common base traits using the `^` prefix in YAML.
4. **Trait Requirements**: Some traits require other traits to function, specified using `Requires<OtherTraitInfo>`.

## Conditions System

The conditions system in OpenRA allows traits to be dynamically enabled, disabled, or modified based on game events and states. This provides a powerful way to create complex, context-sensitive behavior.

### How Conditions Work

1. **Condition Grant/Revoke**: Conditions can be granted and revoked during gameplay.
2. **Tokens**: When a condition is granted, a unique token is returned that must be used to revoke the condition.
3. **Requirement Expressions**: Traits can be configured to require specific conditions using boolean expressions.
4. **External Conditions**: Special conditions that can be granted by external sources like powers, weapons, or Lua scripts.

## Defining Conditions

### Basic Condition Granting

Conditions are defined in actor YAML files. Here's a basic example:

```yaml
GrantCondition@EXAMPLE:
    Condition: example-condition
```

This trait will grant the condition "example-condition" to the actor when the trait is active.

### Conditional Traits

Most traits can be made conditional using `RequiresCondition`:

```yaml
SomeNormalTrait:
    RequiresCondition: example-condition
    # other parameters...
```

This trait will only be active when "example-condition" is granted.

### Condition Types

#### 1. Internal Conditions

Internal conditions are granted and revoked within the same actor.

```yaml
GrantCondition@RANK-ELITE:
    RequiresCondition: rank-veteran >= 4
    Condition: rank-elite

DamageMultiplier@RANK-ELITE:
    RequiresCondition: rank-elite
    Modifier: 80
```

#### 2. External Conditions

External conditions can be granted by one actor to another.

**Receiving External Conditions:**
```yaml
ExternalCondition@INVULNERABILITY:
    Condition: invulnerability

DamageMultiplier@INVULNERABILITY:
    RequiresCondition: invulnerability
    Modifier: 0  # No damage when invulnerable
```

**Granting External Conditions:**
```yaml
GrantExternalConditionPower@IRONCURTAIN:
    Icon: invuln
    Condition: invulnerability
    Duration: 400  # Ticks
```

#### 3. Conditional Triggers

Conditions can be granted based on various triggers:

```yaml
# Grant condition based on prerequisites
GrantConditionOnPrerequisite@HOSPITAL:
    Condition: hospital
    Prerequisites: hosp

# Grant condition based on damage
GrantConditionOnDamageState@DAMAGED:
    Condition: damaged
    ValidDamageStates: Light, Medium, Heavy, Critical

# Grant condition based on terrain
GrantConditionOnTerrain:
    Condition: on-water
    TerrainTypes: Water, River

# Grant condition based on deployment
GrantConditionOnDeploy:
    DeployedCondition: deployed
    UndeployedCondition: undeployed
```

### Condition Expressions

Conditions support complex boolean expressions:

```yaml
# Logical AND
RequiresCondition: condition1 && condition2

# Logical OR
RequiresCondition: condition1 || condition2

# Negation
RequiresCondition: !condition1

# Counting instances
RequiresCondition: condition1 >= 3

# Parentheses for grouping
RequiresCondition: (condition1 || condition2) && !condition3
```

## Common Condition-Granting Traits

1. **GrantCondition**: Basic trait that grants a condition while active.
2. **GrantConditionOnPrerequisite**: Grants a condition when specified prerequisites are available.
3. **GrantConditionOnDamageState**: Grants a condition based on actor damage levels.
4. **GrantConditionOnTerrain**: Grants a condition when on specific terrain types.
5. **GrantConditionOnTileSet**: Grants a condition on specific map tilesets.
6. **GrantConditionOnDeploy**: Grants a condition when an actor is deployed/undeployed.
7. **GrantConditionOnAttack**: Grants a condition when attacking.
8. **GrantConditionOnFaction**: Grants a condition for specific factions.
9. **GrantConditionOnPowerState**: Grants a condition based on power state (low power).
10. **ProximityExternalCondition**: Grants a condition to actors within a range.

## Condition Flow Example

Here's a complete example of how conditions work together:

```yaml
# Hospital building grants healing to infantry
building-hospital:
    GrantExternalConditionToProduced:
        Condition: hospital-heal
        Types: Infantry

# Infantry unit receives healing when damaged and near hospital
infantry-unit:
    ExternalCondition@HOSPITAL-HEAL:
        Condition: hospital-heal

    GrantConditionOnDamageState@DAMAGED:
        Condition: damaged
        ValidDamageStates: Light, Medium, Heavy, Critical

    GrantCondition@HEALING:
        RequiresCondition: hospital-heal && damaged
        Condition: healing

    SelfHealing:
        RequiresCondition: healing
        Step: 5
        Delay: 3
        HealIfBelow: 100%
```

## Advanced Usage

### Timed Conditions

Conditions can be temporary:

```yaml
GrantExternalConditionPower@IRONCURTAIN:
    Duration: 400  # Condition lasts 400 ticks
```

### Condition Counting

Multiple instances of the same condition can be counted:

```yaml
GrantConditionOnAttack:
    Condition: attacking
    RequiredShotsPerInstance: 5
    MaximumInstances: 3  # Can stack up to 3 times
```

### Condition Visualization

Conditions can be visualized with UI elements:

```yaml
TimedConditionBar:
    Condition: invulnerability  # Shows a bar for timed conditions

WithDecoration@HEALING:
    Image: pips
    Sequence: heal
    RequiresCondition: healing
```

## Implementation Details

The conditions system is implemented through several key classes:

1. **ConditionalTrait<T>**: Base class for traits that can be enabled/disabled by conditions.
2. **GrantCondition**: Grants a condition to the actor.
3. **ExternalCondition**: Allows the actor to receive conditions from external sources.
4. **VariableObserver**: Monitors condition changes and triggers appropriate responses.

This modular system makes OpenRA's gameplay mechanics highly flexible and extensible.
