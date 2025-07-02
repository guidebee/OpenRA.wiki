# OpenRA Warhead Types

## 1. SpreadDamage
**Description:**  
Applies damage in a specified radius around the impact point. This is the most common warhead type in the game.

**Key Properties:**
- `Spread`: Radius in which damage is applied (e.g., 128, 426)
- `Damage`: Base damage amount
- `Versus`: Damage modifiers against different armor types (None, Wood, Light, Heavy, Concrete)
- `Falloff`: How damage decreases with distance from impact point
- `ValidTargets`/`InvalidTargets`: What target types can be damaged
- `DamageTypes`: Types of damage applied (e.g., Prone50Percent, TriggerProne, ExplosionDeath)

**Example:**
```yaml
Warhead@1Dam: SpreadDamage
    Spread: 128
    Damage: 4000
    ValidTargets: GroundActor, WaterActor
    Versus:
        None: 30
        Wood: 75
        Light: 75
        Concrete: 50
    DamageTypes: Prone50Percent, TriggerProne, ExplosionDeath