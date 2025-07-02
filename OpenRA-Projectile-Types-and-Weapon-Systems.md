guidebee: list all the projectile types and show me how each projectile works

GitHub Copilot: Here are all the projectile types defined in your `other.yaml` file, along with a summary of how each works based on their configuration:

---

### 1. Bullet
**Used by:**  
- FireballLauncher  
- Flamer  
- Napalm  
- AntFireball  
- Heal  
- Claw  
- Mandible  
- MandibleHeavy  

**How it works:**  
- Has properties like `Speed`, `TrailImage`, `Image`, `LaunchAngle`, `Inaccuracy`, and `Blockable`.
- Delivers its warhead to the target, which can be configured for spread, damage, versus modifiers, and special effects (e.g., smudges, explosions).
- Example:  
  - `FireballLauncher` uses a fast bullet with a trail and image.
  - `Flamer` uses a bullet with high inaccuracy and a specific launch angle.
  - `Napalm` uses a slow, unblockable bullet with a unique image.

---

### 2. TeslaZap
**Used by:**  
- ^TeslaWeapon  
- TeslaZap  
- PortaTesla  
- TTankZap  

**How it works:**  
- Represents a special projectile for Tesla-based weapons.
- Likely visualized as a zap or beam.
- Delivers high damage, often with electricity-related damage types and effects.
- Can have custom spread, damage, and versus values.

---

### 3. InstantHit
**Used by:**  
- DogJaw  
- DemoTruckTargeting  

**How it works:**  
- Hits the target instantly (no travel time).
- Used for attacks that should be immediate, such as melee or special targeting.
- Delivers its warhead directly to the target.

---

#### Summary Table

| Projectile Type | Used By                | Key Properties / Behavior                                                                 |
|-----------------|-----------------------|-------------------------------------------------------------------------------------------|
| Bullet          | FireballLauncher, Flamer, Napalm, AntFireball, Heal, Claw, Mandible, MandibleHeavy | Speed, TrailImage, Image, LaunchAngle, Inaccuracy, Blockable, delivers warhead with effects |
| TeslaZap        | ^TeslaWeapon, TeslaZap, PortaTesla, TTankZap | Special zap/beam, high damage, electricity effects, custom spread/damage/versus            |
| InstantHit      | DogJaw, DemoTruckTargeting | No travel time, instant effect, used for melee or special targeting                        |

---

If you want to see the exact configuration for any specific projectile, let me know!

guidebee: scan all ymal files in weapons directory, give me the full list of projectile types and how they work

GitHub Copilot: Here is a comprehensive list of all projectile types defined in the weapons directory (from both `other.yaml` and `ballistics.yaml`), along with a summary of how each works:

---

## 1. Bullet

**Where used:**  
- Most weapons in both files, including cannons, artillery, flamers, fireball launchers, napalm, grenades, depth charges, claws, mandibles, and healing/repair weapons.

**How it works:**  
- Represents a physical projectile that travels from the attacker to the target.
- Configurable properties:  
  - `Speed`: How fast the bullet travels.
  - `Image`: Visual representation.
  - `TrailImage`, `ContrailLength`: Visual effects for the projectile's path.
  - `Shadow`: Whether the projectile casts a shadow.
  - `Blockable`: If true, can be intercepted by defenses.
  - `LaunchAngle`, `Inaccuracy`: Used for arcing or inaccurate shots (e.g., artillery, grenades).
- Delivers a warhead on impact, which can cause damage, create effects (explosions, smudges), or trigger sounds.

---

## 2. TeslaZap

**Where used:**  
- Tesla-based weapons (e.g., TeslaZap, PortaTesla, TTankZap).

**How it works:**  
- Represents an instant or near-instant electrical attack.
- Likely visualized as a zap or beam.
- Delivers high damage, often with electricity-related damage types and special effects.
- Can have custom spread, damage, and versus values.

---

## 3. InstantHit

**Where used:**  
- DogJaw, DemoTruckTargeting.

**How it works:**  
- No travel time; the effect is applied instantly to the target.
- Used for melee attacks or special targeting (e.g., dog bite, detonation targeting).
- Delivers its warhead directly to the target.

---

## Summary Table

| Projectile Type | Used By (examples)                | Key Properties / Behavior                                                                 |
|-----------------|-----------------------------------|-------------------------------------------------------------------------------------------|
| Bullet          | Cannons, Artillery, Flamers, FireballLauncher, Napalm, Grenade, DepthCharge, Claw, Mandible, Heal, Repair | Speed, Image, Trail/Contrail, Shadow, Blockable, LaunchAngle, Inaccuracy, delivers warhead with effects |
| TeslaZap        | TeslaZap, PortaTesla, TTankZap    | Instant/beam zap, high damage, electricity effects, custom spread/damage/versus            |
| InstantHit      | DogJaw, DemoTruckTargeting        | No travel time, instant effect, used for melee or special targeting                        |

---

### Example: Bullet Projectile (from ballistics.yaml)
```yaml
Projectile: Bullet
    Speed: 682
    Image: 120MM
    Shadow: True
```
- This bullet travels at speed 682, uses the 120MM image, and casts a shadow.

### Example: TeslaZap Projectile (from other.yaml)
```yaml
Projectile: TeslaZap
```
- This is a special zap/beam projectile for Tesla weapons.

### Example: InstantHit Projectile (from other.yaml)
```yaml
Projectile: InstantHit
```
- This applies the effect instantly (e.g., dog bite).

---

If you want details for a specific weapon or projectile configuration, let me know!

guidebee: scan all files in weapons, list all projectile types and weapon types ,then show me how they works, in markdown format

GitHub Copilot: I'll scan all files in the weapons directory to compile a comprehensive list of projectile types and weapon types. Let me read each of these files to gather all projectile types and weapon types: Based on the YAML files I've scanned from the weapons directory, here's a comprehensive analysis of all projectile types and how they work in OpenRA:

# OpenRA Projectile Types and Weapon Systems

## Projectile Types

### 1. Bullet
**Description:**  
A standard projectile that travels from the attacker to the target along a straight or ballistic path.

**Key Properties:**
- `Speed`: Determines how fast the projectile moves (e.g., 682, 853)
- `Image`: Visual representation of the projectile (e.g., 120MM, 50CAL, BOMBLET)
- `Shadow`: Whether the projectile casts a shadow (True/False)
- `TrailImage`: Visual effect trailing behind (e.g., fb2, fb4, smokey)
- `LaunchAngle`: Angle at which the projectile is fired (especially for artillery)
- `Inaccuracy`: Random deviation from the target point
- `Blockable`: Whether defenses can intercept the projectile
- `ContrailLength`: Length of the contrail effect

**Used By:**
- Cannons (^Cannon, 25mm, 90mm, 105mm, 120mm)
- Artillery pieces (^Artillery, 155mm, 8Inch)
- Flamethrowers (Flamer, FireballLauncher)
- Explosive weapons (Napalm, Grenade, DepthCharge)

**Example:**
```yaml
Projectile: Bullet
    Speed: 682
    Image: 120MM
    Shadow: True
```

### 2. Missile
**Description:**  
A guided projectile with advanced movement characteristics, typically used for anti-air, anti-tank, or long-range weapons.

**Key Properties:**
- `Speed`: Movement speed
- `Arm`: Time/distance before the missile becomes active
- `HorizontalRateOfTurn`: How quickly the missile can change direction
- `RangeLimit`: Maximum distance the missile can travel
- `Inaccuracy`: Random deviation from the target point
- `Image`: Visual representation
- `TrailImage`: Visual effect behind the missile
- `ContrailLength`: Length of the contrail effect
- `CloseEnough`: How close to the target is considered a hit
- `CruiseAltitude`: Height at which the missile flies
- `BoundToTerrainType`: Restricts missile to specific terrain (e.g., Water for torpedoes)

**Used By:**
- Anti-ground missiles (^AntiGroundMissile, Dragon, Maverick)
- Anti-air missiles (^AntiAirMissile, Nike, RedEye, HellfireAA)
- Submarine weapons (TorpTube, ^SubMissileDefault)
- Vehicle-mounted missiles (MammothTusk, Stinger)

**Example:**
```yaml
Projectile: Missile
    Speed: 213
    Arm: 2
    Blockable: false
    ContrailLength: 10
    Inaccuracy: 128
    Image: DRAGON
    Shadow: True
    HorizontalRateOfTurn: 20
    RangeLimit: 6c0
```

### 3. InstantHit
**Description:**  
An immediate-effect projectile with no travel time, typically used for high-velocity weapons or special abilities.

**Key Properties:**
- `Blockable`: Whether it can be intercepted (rarely set for InstantHit)

**Used By:**
- Anti-aircraft guns (^AACannon, ZSU-23, FLAK-23-AA)
- Machine guns (^HeavyMG, ^LightMG, ChainGun, Vulcan)
- Sniper rifles (^SnipeWeapon, SilencedPPK, Colt45)
- Special weapons (BarrelCluster, DogJaw)

**Example:**
```yaml
Projectile: InstantHit
    Blockable: true
```

### 4. TeslaZap
**Description:**  
A specialized electrical attack projectile, visualized as an electrical discharge or beam.

**Key Properties:**
- No specific properties defined in these examples - appears to be a specialized type

**Used By:**
- Tesla-based weapons (^TeslaWeapon, TeslaZap, PortaTesla, TTankZap)

**Example:**
```yaml
Projectile: TeslaZap
```

### 5. GravityBomb
**Description:**  
A projectile that falls from above, affected by gravity, typically used for air-dropped weapons.

**Key Properties:**
- `Image`: Visual representation
- `OpenSequence`: Animation to play (e.g., parachute opening)
- `Velocity`: Initial movement vector (x, y, z)
- `Acceleration`: How the velocity changes over time
- `Shadow`: Whether it casts a shadow

**Used By:**
- Paratrooper bombs (ParaBomb)

**Example:**
```yaml
Projectile: GravityBomb
    Image: PARABOMB
    OpenSequence: open
    Velocity: 0, 0, -50
    Acceleration: 0, 0, 0
    Shadow: False
```

## Weapon Types and Categories

### 1. Ballistic Weapons
- **Cannons** (`^Cannon`, `25mm`, `90mm`, `105mm`, `120mm`, `TurretGun`)
  - Medium-range, high-damage weapons
  - Use Bullet projectiles with medium to high speed
  - Effective against vehicles and structures

- **Artillery** (`^Artillery`, `155mm`, `8Inch`, `2Inch`)
  - Long-range, high-damage, area-effect weapons
  - Use Bullet projectiles with arcing trajectories (LaunchAngle: 62)
  - High inaccuracy but large damage radius

- **Small Arms** (`^HeavyMG`, `^LightMG`, `ChainGun`, `Pistol`, `M1Carbine`, `M60mg`)
  - Short to medium range weapons
  - Use InstantHit projectiles
  - Effective against infantry, light vehicles

- **Sniper Weapons** (`^SnipeWeapon`, `SilencedPPK`, `Colt45`)
  - Medium-range, high-damage, precision weapons
  - Use InstantHit projectiles
  - Extremely effective against infantry

### 2. Missile Weapons
- **Anti-Ground Missiles** (`^AntiGroundMissile`, `Dragon`, `Maverick`, `APTusk`)
  - Medium to long range
  - Effective against vehicles and structures
  - Use guided Missile projectiles with medium turn rate

- **Anti-Air Missiles** (`^AntiAirMissile`, `Nike`, `RedEye`, `HellfireAA`, `StingerAA`)
  - Medium to long range
  - Specialized against aircraft
  - Use fast Missile projectiles with high turn rates

- **Naval Missiles** (`TorpTube`, `^SubMissileDefault`, `SubMissile`)
  - Long-range underwater weapons
  - Use specialized Missile or Bullet projectiles
  - Bound to water terrain

### 3. Special Weapons
- **Tesla Weapons** (`^TeslaWeapon`, `TeslaZap`, `PortaTesla`, `TTankZap`)
  - Medium-range electrical weapons
  - Use TeslaZap projectiles
  - High damage against most targets

- **Fire Weapons** (`^FireWeapon`, `Flamer`, `FireballLauncher`, `Napalm`)
  - Short to medium range
  - Use Bullet projectiles with special visual effects
  - Leave scorch marks and cause fire damage

- **Superweapons** (`Atomic`, `MiniNuke`, `CrateNuke`)
  - Extremely high damage over large areas
  - Multiple damage phases with increasing radius
  - Visual and game effects (screen shake, flash)

- **Support Weapons** (`Heal`, `Repair`, `Demolish`, `MADTankThump`)
  - Specialized utility weapons
  - Can heal units, repair structures, or create unique effects

### 4. Anti-Personnel Weapons
- **Dog Attacks** (`DogJaw`)
  - Melee-range instant kill against infantry
  - Uses InstantHit projectile

- **Explosives** (`BarrelExplode`, `ATMine`, `APMine`)
  - Area damage weapons
  - Often triggered by proximity or manual detonation

## Key Mechanics

### Damage System
- **SpreadDamage**: Most common warhead type
  - `Spread`: Area of effect radius
  - `Damage`: Base damage amount
  - `Versus`: Damage multipliers against different armor types
  - `Falloff`: How damage decreases with distance from impact
  - `ValidTargets`/`InvalidTargets`: What can be damaged

### Special Effects
- **CreateEffect**: Visual and sound effects
  - `Explosions`: Visual effect to display
  - `ImpactSounds`: Sound to play on impact

- **LeaveSmudge**: Terrain decoration
  - `SmudgeType`: Type of mark left (Crater, Scorch)
  - `Size`: Size of the smudge

### Advanced Mechanics
- **FireCluster**: Creates secondary explosions
- **DestroyResource**: Removes resources from the map
- **CreateResource**: Adds resources to the map
- **ShakeScreen**: Visual effect that shakes the player's view
- **FlashEffect**: Creates a flash effect (e.g., nuclear)

This comprehensive breakdown shows the diverse range of projectiles and weapon systems in OpenRA, each designed for specific tactical purposes within the game.