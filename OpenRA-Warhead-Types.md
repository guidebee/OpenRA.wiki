# OpenRA Warhead Types

Below is a comprehensive list of all warhead types available in OpenRA:

## Base Class

### Warhead
- **Description**: Base warhead class. This can be used to derive other warheads from.

## Damage Warheads

### DamageWarhead
- **Description**: Abstract base class for damage-causing warheads.
- **Properties**:
  - `Damage`: How much (raw) damage to deal.
  - `DamageTypes`: Types of damage that this warhead causes.
  - `Versus`: Damage percentage versus each armor type.

### SpreadDamageWarhead
- **Description**: Apply damage in a specified range.
- **Properties**:
  - `Spread`: Range between falloff steps.
  - `Falloff`: Damage percentage at each range step.

### TargetDamageWarhead
- **Description**: Apply damage to the targeted actor.
- **Properties**:
  - `Spread`: Damage will be applied to actors in this area. A value of zero means only targeted actor will be damaged.

### HealthPercentageDamageWarhead
- **Description**: Apply damage based on the target's health.

## Effect Warheads

### CreateEffectWarhead
- **Description**: Spawn a sprite with sound.

### LeaveSmudgeWarhead
- **Description**: Creates a smudge in `SmudgeLayer`.
- **Properties**:
  - `Size`: Size of the area. A smudge will be created in each tile.
  - `SmudgeType`: Type of smudge to apply to terrain.

### ShakeScreenWarhead
- **Description**: Makes the screen shake.
- **Properties**:
  - `Duration`: Duration of the shaking.
  - `Intensity`: Shake intensity.
  - `Multiplier`: Shake multipliers by the X and Y axis.

### FlashEffectWarhead
- **Description**: Used to trigger a FlashPostProcessEffect trait on the world actor.
- **Properties**:
  - `FlashType`: Corresponds to `Type` from `FlashPostProcessEffect` on the world actor.
  - `Duration`: Duration of the flashing, measured in ticks.

### FlashTargetsInRadiusWarhead
- **Description**: Trigger a flash effect on the targeted actor, or actors within a circle.
- **Properties**:
  - `ActorFlashOverlayColor`: The overlay color to display when ActorFlashType is Overlay.
  - `ActorFlashOverlayAlpha`: The overlay transparency to display when ActorFlashType is Overlay.
  - `ActorFlashTint`: The tint to apply when ActorFlashType is Tint.

## Resource Warheads

### CreateResourceWarhead
- **Description**: Creates resources in a circle.
- **Properties**:
  - `Size`: Size of the area. The resources are seeded within this area.
  - `AddsResourceType`: Will this splatter resources and which?

### DestroyResourceWarhead
- **Description**: Destroys resources in a circle.
- **Properties**:
  - `Size`: Size of the area. The resources are removed within this area.
  - `ResourceAmount`: Amount of resources to be removed. If negative or zero, all resources within the area will be removed.
  - `ResourceTypes`: Resource types to remove with this warhead. If empty, all resource types will be removed.

## Special Effect Warheads

### ChangeOwnerWarhead
- **Description**: Interacts with the `TemporaryOwnerManager` trait.
- **Properties**:
  - `Duration`: Duration of the owner change (in ticks). Set to 0 to make it permanent.
  - `Range`: Range in which actors will be affected.

### FireClusterWarhead
- **Description**: Fires weapons from the point of impact.
- **Properties**:
  - `Weapon`: Has to be defined in weapons.yaml as well.
  - `RandomClusterCount`: Number of weapons fired at random 'x' cells. Negative values will result in a number equal to 'x' footprint cells fired.

### GrantExternalConditionWarhead
- **Description**: Grant an external condition to hit actors.
- **Properties**:
  - `Condition`: The condition to apply. Must be included in the target actor's ExternalConditions list.
  - `Duration`: Duration of the condition (in ticks). Set to 0 for a permanent condition.
  - `Range`: Range in which actors will be affected.