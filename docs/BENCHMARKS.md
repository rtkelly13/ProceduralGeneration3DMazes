# Benchmarks

BenchmarkDotNet benchmarks for the performance-critical code, under `benchmarks/`.

## Running Benchmarks

```bash
# List all available benchmarks
cd benchmarks && dotnet run -c Release -- --list flat

# Run all benchmarks (takes several minutes)
cd benchmarks && dotnet run -c Release

# Run specific benchmark class
cd benchmarks && dotnet run -c Release -- --filter "*MazeGeneration*"

# Quick run for development
cd benchmarks && dotnet run -c Release -- --filter "*ShortestPath*" -j short

# When running benchmarks as an AI agent, pipe through tail to reduce output
cd benchmarks && dotnet run -c Release -- --filter "*ShortestPath*" -j short 2>&1 | tail -30
```

## Benchmark Categories

| File | Benchmarks |
|------|------------|
| `MazeGenerationBenchmarks.cs` | Algorithm comparison (Backtracker, GrowingTree, BinaryTree) at various sizes |
| `PathfindingBenchmarks.cs` | GraphBuilder and ShortestPathSolver at various maze sizes |
| `HelperBenchmarks.cs` | ArrayHelper.Shuffle, DirectionsFlagParser performance |

## When Making Performance Changes

**Always benchmark before and after changes:**

1. Run relevant benchmarks before making changes:
   ```bash
   cd benchmarks && dotnet run -c Release -- --filter "*YourArea*" --exporters json
   ```

2. Make your changes

3. Run the same benchmarks after:
   ```bash
   cd benchmarks && dotnet run -c Release -- --filter "*YourArea*" --exporters json
   ```

4. Compare results in `benchmarks/BenchmarkDotNet.Artifacts/`

## Key Performance-Critical Areas

- `ShortestPathSolver.ProcessGraph` - Hybrid Dijkstra: O(n²) for small graphs, PriorityQueue O(n log n) for large graphs (threshold: 1500 nodes)
- `GrowingTreeAlgorithmLinkedList` - Uses `ElementAt()` which is O(n) on LinkedList
- `DirectionsFlagParser.SplitDirectionsFromFlag` - Called frequently, allocates arrays
- Maze generation algorithms - Main user-facing performance

