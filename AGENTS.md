# Agent Instructions

## Project Overview

This is a **Godot 4 C#** procedural maze generation project. It generates 3D mazes using various algorithms and provides visualization and solving capabilities.

## Build Commands

```bash
# Build the main project
dotnet build

# Build and run tests
cd tests && dotnet test

# Run tests with coverage
cd tests && dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura /p:CoverletOutput=./coverage/

# Run specific test category
cd tests && dotnet test --filter "FullyQualifiedName~AgentTests"

# Run experiments (benchmarking/analysis)
cd experiments && dotnet run

# Run benchmarks (performance testing)
cd benchmarks && dotnet run -c Release

# Run specific benchmark
cd benchmarks && dotnet run -c Release -- --filter "*ShortestPath*"

# Quick benchmark run
cd benchmarks && dotnet run -c Release -- --job short
```

## Architecture

Manual DI through `ServiceContainer.cs`; behaviour lives in Godot-free classes (`MazeSession`), and
Godot nodes are thin adapters (`GameState`). Generation runs settings → model → algorithm →
dead-end filler → heuristics. Directions are flags (`Left`/`Right` on X, `Back`/`Forward` on Y,
`Down`/`Up` on Z), and Forward renders *down* the screen. The classes, the flow and the test files are
in [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

## File Locations

- Main project: `ProceduralGeneration3DMazes.csproj`; new maze logic goes in `scripts/maze/` (no Godot), wired in `ServiceContainer.cs`
- Tests: `tests/ProceduralMaze.Tests.csproj`
- Experiments: `experiments/ProceduralMaze.Experiments.csproj`
- Benchmarks: `benchmarks/ProceduralMaze.Benchmarks.csproj`
- Godot scenes: `scenes/*.tscn`
- Maze logic: `scripts/maze/`
- Session state/behaviour (Godot-free): `scripts/session/`
- UI code: `scripts/ui/`
- Web test bridge: `scripts/testing/`
- Build identity (About screen): `scripts/build/`

## Testing

Four layers, each with a different cost. **Push tests down** — see
[docs/TESTING.md](./docs/TESTING.md) for which to use.

| Layer | Command | Needs |
|---|---|---|
| Unit + integration (584 tests, ~1s) | `cd tests && dotnet test` | .NET only |
| Scene / UI (in-engine) | `dotnet build -p:IncludeSceneTests=true` then `godot --headless --path . res://tests/scene/scene_tests.tscn` | Godot binary |
| Functional (browser) | `cd tests/visual && npx playwright test --project=functional` | deployed build |
| Visual | `cd tests/visual && npx playwright test --project=maze` | deployed build |

**Keep behaviour out of Godot types.** New logic belongs in a plain C# class that the unit
suite compiles (`scripts/session/`, `scripts/maze/`); Godot `Node` subclasses should be thin
adapters that forward to it — `GameState` → `MazeSession` is the pattern. Adding a file to the
test project's `<Compile Include>` list is a claim that it is Godot-free, and the build
enforces that claim. Only genuinely engine-bound code (drawing, input, node wiring, scene
lifecycle) should need scene tests. Browser tests need the in-app test bridge
([docs/TEST_BRIDGE.md](./docs/TEST_BRIDGE.md)) because a Godot web export is a single
`<canvas>` with no DOM for Playwright to query.

## Randomness & Determinism (read before touching generation)

Maze generation is **seed-deterministic**: the same `MazeGenerationSettings.Seed` plus the
same settings always produces the same maze. Golden-file regression testing depends on it.
See [docs/REGRESSION_TESTING.md](./docs/REGRESSION_TESTING.md).

**The rule: all randomness goes through an injected `IRandomValueGenerator`.**

```csharp
// Yes — injected, seeded, reproducible
_randomValueGenerator.Shuffle(carvableDirections);
var n = _randomValueGenerator.GetNext(0, size.X - 1);   // INCLUSIVE range

// No — process-global, unseedable, silently breaks reproducibility
Random.Shared.Shuffle(directions);
var r = new Random().Next(10);
```

Banned in `scripts/maze/`: `Random.Shared`, `new Random(`, `Guid.NewGuid`,
`DateTime.Now/UtcNow` (use the injected `ISystemClock`). `RandomnessDisciplineTests`
enforces this by scanning source and fails the build with the offending line.

The only exempt files are `RandomValueGenerator.cs` and `SystemClock.cs`, the designated
injected sources. Adding to that exemption list adds a global-state escape hatch.

**Reproducing a bug:** every result carries `MazeGenerationResults.Seed`, including runs
that didn't ask for a seed. Put that value in `settings.Seed` to regenerate the exact maze.

**Threading:** a generator instance is deliberately not thread-safe — per-instance state is
what makes seeding work. Give each concurrent pipeline its own `ServiceContainer`, as the
test suite does. Nothing in the maze pipeline is currently concurrent.

## Web Export Constraints (read before adding BCL dependencies)

This project ships a browser build (`maze.ryankelly.dev`) via an **experimental**
C#→WASM export on a community-patched Godot editor. See
[docs/WEB_EXPORT.md](./docs/WEB_EXPORT.md) for how it works and
[docs/WEB_EXPORT_UPSTREAM.md](./docs/WEB_EXPORT_UPSTREAM.md) for what official support waits on.

**The web runtime is a subset of desktop .NET. These fail *only* in the browser — the
desktop build and the whole test suite stay green:**

| Don't use | Why |
|---|---|
| Culture-sensitive formatting/parsing | `InvariantGlobalization=true` is forced; culture data is trimmed out |
| `System.Security.Cryptography` | Crypto BCL APIs are non-functional in the patched runtime |
| GDExtension / native addons | The .NET runtime is built without position-independent code |

Prefer `CultureInfo.InvariantCulture` explicitly, and keep `scripts/maze/` free of
platform-specific BCL calls. If you add anything in the table above, **test it on web
explicitly** — a green desktop CI proves nothing about the browser build.

- **CI step bodies live in script files, not YAML**, and take values through `env:`, never `${{ }}`.
- **To check a branch on the web, dispatch `web-export.yml` on that ref**, not `/preview`, which
  always runs the default branch's workflow.
- **Toolchain versions live only in `.github/web-toolchain.env`**; `Godot.NET.Sdk` must match at
  patch level, and CI fails on drift.

The reasons, the build stamp and how to read a deploy's result are in
[docs/BUILD_VERIFICATION.md](./docs/BUILD_VERIFICATION.md).

## Running the Game

```bash
# From Godot editor - open project and press F5
# Or from command line:
/path/to/godot --path .
```

## Performance Testing

Benchmark before and after any performance change. How to run them, what each covers and the hot
paths are in [docs/BENCHMARKS.md](./docs/BENCHMARKS.md).

## 🛑 Repository Conventions & Workflow Policy

1. **Squash Merge Only**: All pull requests must be merged into `main` using **Squash and Merge** exclusively.
2. **Delete Branch on Merge**: Feature branches must be automatically deleted immediately upon merge into `main`.
3. **Linear History**: Maintain a strictly linear history. Rebase feature branches onto `main` before merging; no merge commits allowed.
4. **Direct Push Protection**: Non-force direct pushes to `main` are blocked; PR mechanism required (force pushes permitted when needed).
5. **Local Temp & Worktree Directory**: All temporary files, local databases, scratch files, and git worktrees MUST go inside the root `/temp/` directory (gitignored).
6. **Gitignored Local TODO File**: A root `TODO.md` file MUST exist for local task tracking and be gitignored.
