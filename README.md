# Boids Quadtree Simulation

A real-time 2D **Boids flocking simulation** written in **C11** with **raylib**, demonstrating spatial partitioning via a **Quadtree** data structure to accelerate neighbor queries, incremental tree updates, and nearest-neighbor searches.

## Features

- **Classic Boids Flocking Rules:** Separation, Alignment, and Cohesion over a 2D toroidal/bounded world (`1000 × 700`).
- **Three Neighbor-Search Modes (switchable live):**
  - `brute` — $O(N^2)$ linear scan over all boids.
  - `quadtree` — Rebuilds a Quadtree every frame and performs range queries.
  - `update` — Maintains a persistent Quadtree across frames, incrementally moving only boids that crossed leaf boundaries and merging underpopulated subtrees.
- **Spatial Quadtree Implementation (`src/quadtree.c`):**
  - Dynamic splitting (`LEAF_CAPACITY = 4`, `MAX_DEPTH = 10`) and recursive merging.
  - Axis-aligned bounding-box range queries (`qtQuery`).
  - Branch-and-bound nearest-neighbor search (`qtNearest`).
  - Tree diagnostics (`qtHeight`, `qtCountNodes`, `qtPrint`).
- **Interactive Visualization:** Toggle Quadtree bounding-box overlay, switch algorithms in real time, and monitor per-frame update latency and FPS.
- **Automated Test Suite & Memory Leak Checking:** 55 unit and integration tests with built-in allocation tracking (`tests/memcheck.c`) and optional AddressSanitizer support.
- **Headless Benchmarking CLI (`bench`):** Compare algorithm performance across configurable flock sizes, frame counts, seeds, and spawn patterns.

## Project Structure

```text
.
├── src/
│   ├── boid.h          # Boid struct definition
│   ├── dynarray.h      # Dynamic array used by quadtree leaves and queries
│   ├── quadtree.h/.c   # Quadtree data structure (insert, split, query, remove, merge, nearest)
│   ├── boids.h/.c      # Flocking simulation, brute-force & quadtree neighbor search, incremental update
│   ├── main.c          # Interactive raylib visualization window
│   ├── bench.c         # Headless benchmark runner
│   └── timer.h         # High-resolution cross-platform timer
├── tests/
│   ├── tests.c         # 55 unit & integration tests
│   └── memcheck.h/.c   # Allocation tracking for memory-leak detection
├── raylib/             # Bundled minimal raylib 5.5 source (no external install required)
└── Makefile            # Cross-platform build script (Windows / macOS / Linux)
```

## Prerequisites

`raylib` 5.5 is bundled in `raylib/` and compiled automatically on the first build. You only need `gcc` and `make`:

- **Windows:** [w64devkit](https://github.com/skeeto/w64devkit/releases) (includes `gcc` and `make`)
- **macOS:** `xcode-select --install`
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt install build-essential libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev
  ```

## Build & Run

```bash
# Build the interactive simulation (first build also compiles bundled raylib)
make

# Run the simulation
./boids        # Linux / macOS
./boids.exe    # Windows
```

### Interactive Controls

| Key | Action |
|---|---|
| `M` | Cycle neighbor-search method (`brute` → `quadtree` → `update`) |
| `T` | Toggle Quadtree bounding-box visualization |
| `R` | Restart with a new random flock |

## Testing

Run the full automated test suite (55 checks including memory-leak verification):

```bash
make test
```

On Linux/macOS, you can also run with AddressSanitizer and UndefinedBehaviorSanitizer:

```bash
make asan
```

## Benchmarks

Build and run the headless benchmark tool:

```bash
make bench
./bench --method brute --n 5000 --frames 30
./bench --method quadtree --n 5000 --frames 30
./bench --method update --n 5000 --frames 30
```

Sample results (seed `42`, random spawn):

| Boids (`n`) | Method | Avg Frame Time | Tree Upkeep |
|---:|---|---:|---:|
| 1,000 | `brute` | 1.00 ms | — |
| 1,000 | `quadtree` | 1.00 ms | 0.19 ms |
| 1,000 | `update` | 0.88 ms | 0.13 ms |
| 5,000 | `brute` | 23.69 ms | — |
| 5,000 | `quadtree` | 13.57 ms | 1.03 ms |
| 5,000 | `update` | 14.91 ms | 1.08 ms |

Additional benchmark flags: `--frames <N>`, `--seed <S>`, `--spawn same-point`, `--nearest <K>`.

## Cleanup

```bash
make clean
```

## License

The bundled `raylib/` sources are licensed under the zlib/libpng license (see `raylib/LICENSE`).
