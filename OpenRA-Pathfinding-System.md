# OpenRA Pathfinding System

## Coordinate Systems in OpenRA

Despite OpenRA being a 2D real-time strategy game, it internally uses a 3D coordinate system for many of its calculations, including pathfinding. This document explains how the coordinate systems work and how they relate to the pathfinding mechanism.

### Coordinate Types

OpenRA uses several coordinate types for different purposes:

1. **CPos (Cell Position)** - Discrete cell coordinates used for the game grid
2. **WPos (World Position)** - 3D world coordinates used for precise positioning
3. **WVec (World Vector)** - 3D vector used for movement and distances
4. **MPos (Map Position)** - Map coordinates used for the internal map representation
5. **PPos (Projected Position)** - Projected map coordinates

### 3D World Coordinates (WPos)

While OpenRA appears to be a 2D game, it actually uses a 3D coordinate system internally:

```csharp
public readonly struct WPos
{
    public readonly int X, Y, Z;

    public WPos(int x, int y, int z) { X = x; Y = y; Z = z; }
    // ...
}
```

The Z-coordinate is particularly important for:
- Terrain height representation
- Accurate movement calculations
- Proper rendering of units on different elevation levels
- Projectile trajectory calculations

### Cell to World Conversion

When converting between cell coordinates (CPos) and world coordinates (WPos), the game performs several calculations that involve the Z-axis. For isometric maps (the standard view in Command & Conquer-style games), the conversion is particularly complex:

```csharp
public WPos CenterOfCell(CPos cell)
{
    // For isometric maps
    var z = Height.TryGetValue(cell, out var height) ?
            724 * height + Grid.Ramps[Ramp[cell]].CenterHeightOffset : 0;
    return new WPos(724 * (cell.X - cell.Y + 1), 724 * (cell.X + cell.Y + 1), z);
}
```

The Z value is calculated based on:
- The terrain height at that cell
- Additional height offset for ramps

## Pathfinding Implementation

OpenRA uses a hierarchical implementation of the A* pathfinding algorithm that accounts for 3D terrain.

### The A* Algorithm

The core pathfinding is based on the A* algorithm, which finds the shortest path from a source to a destination by:

1. Maintaining an open set of nodes to be evaluated
2. Calculating costs for each potential path
3. Using a heuristic to estimate the remaining distance to the goal
4. Expanding the search from the most promising nodes

### Hierarchical Pathfinding

To improve performance, OpenRA implements a hierarchical pathfinding system:

```csharp
public sealed class HierarchicalPathFinder
{
    // This value determined via empiric testing as the best performance trade-off.
    const int GridSize = 10;

    // ...other fields and methods
}
```

The hierarchical approach:
1. Divides the map into grids of cells
2. Creates an abstract graph of these grids
3. First finds a path on this high-level abstract graph
4. Then finds detailed paths within each grid section

This significantly improves performance for long-distance pathfinding.

### 3D Considerations in Pathfinding

The pathfinding system accounts for terrain height in several ways:

1. **Movement Cost Calculation**: Locomotors (movement types) calculate different costs for moving up or down slopes

2. **Height-based Accessibility**: Some areas may be inaccessible due to height differences

3. **Layer System**: OpenRA supports multiple movement layers (ground, tunnels, bridges) implemented as part of the 3D coordinate system

4. **Terrain Ramping**: Special handling for ramps that connect different height levels

### Path Search Implementation

The `PathSearch` class handles the actual path finding:

```csharp
public sealed class PathSearch : IDisposable
{
    // ...

    public static PathSearch ToTargetCell(
        World world, Locomotor locomotor, Actor self,
        IEnumerable<CPos> froms, CPos target, BlockedByActor check,
        int heuristicWeightPercentage,
        /* other parameters */)
    {
        // Implementation details...
    }

    // ...
}
```

Path searches consider:
- Terrain type and height
- Actor blocking (units blocking movement)
- Custom movement costs
- Locomotor-specific rules (e.g., vehicles vs. infantry)

### Coordinate Conversion in Pathfinding

During pathfinding, the system frequently converts between coordinate types:

1. **CPos to WPos**: To get precise world positions from cell coordinates
2. **WPos to CPos**: To determine which cell contains a given world position
3. **MPos to CPos and vice versa**: For internal map calculations

For isometric maps, these conversions involve complex mathematics that take height into account:

```csharp
public CPos CellContaining(WPos pos)
{
    // For isometric maps
    var u = (pos.Y + pos.X - 724) / 1448;
    var v = (pos.Y - pos.X + (pos.Y > pos.X ? 724 : -724)) / 1448;
    return new CPos(u, v);
}
```

## Summary

While OpenRA appears to be a 2D game, it uses a full 3D coordinate system internally for greater precision in:

1. Unit positioning and movement
2. Terrain representation with height
3. Pathfinding across varied terrain
4. Projectile physics
5. Visual effects

This 3D system allows OpenRA to accurately simulate the classic Command & Conquer gameplay while providing a modern implementation that handles complex terrain and movement scenarios.

The pathfinding system leverages this 3D representation to find optimal paths that account for terrain height, obstacles, and different movement capabilities of units, providing realistic movement in what appears to be a 2D strategy game.
