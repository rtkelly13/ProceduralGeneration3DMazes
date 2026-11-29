# Architecture

How the maze code is put together: services, the generation flow, and the direction and coordinate
systems.

## Dependency Injection

The project uses manual DI via `ServiceContainer.cs`. All services are instantiated in the constructor - no runtime DI framework.

```csharp
var services = new ServiceContainer();
var result = services.MazeGenerationFactory.GenerateMaze(settings);
```

## Key Classes

| Class | Purpose |
|-------|---------|
| `MazeSession` | **Godot-free** session state and operations — where behaviour belongs |
| `GameState` | Thin Godot autoload adapter forwarding to `MazeSession` |
| `ServiceContainer` | Manual DI container, instantiates all services |
| `MazeGenerationFactory` | Main entry point for maze generation |
| `MazeJumper` | Navigate through a generated maze |
| `ShortestPathSolver` | Dijkstra-based pathfinding |

## Maze Generation Flow

1. `MazeGenerationSettings` → Configuration
2. `MazeModelFactory` → Creates maze model (Model1/2/3)
3. `Algorithm.GenerateMaze()` → Carves passages
4. `DeadEndFiller` → Wraps model for dead-end hiding
5. `HeuristicsGenerator` → Calculates statistics and shortest path
6. `MazeGenerationResults` → Final output with maze and stats

## Direction System

Directions are flags-based for efficient storage:

```csharp
public enum Direction
{
    None = 0,
    Left = 1, Right = 2,
    Down = 4, Up = 8,
    Back = 16, Forward = 32
}
```

- **X axis**: Left (-X), Right (+X)
- **Y axis**: Back (-Y), Forward (+Y)
- **Z axis**: Down (-Z), Up (+Z)

## Coordinate System

In Godot 2D rendering:
- Positive Y goes **down** on screen
- Forward (Y+1 in maze) renders as going **down**
- Back (Y-1 in maze) renders as going **up**

## Test files

| File | Purpose |
|------|---------|
| `MazeGenerationTests.cs` | Basic maze generation, all algorithms |
| `MazeConnectivityTests.cs` | Path finding, connectivity verification |
| `AgentTests.cs` | PerfectAgent, RandomAgent behavior |
| `MazeComponentTests.cs` | MazeHelper, MazeJumper, utility classes |
| `EdgeCaseTests.cs` | Small mazes, edge cases, direction parsing |
