# Rubik's Cube Solver

A high-performance C++ implementation of a Rubik's Cube solver featuring multiple solving algorithms and optimized data representations. This project demonstrates advanced algorithmic techniques including pattern databases, heuristic search, and efficient state space representation for solving the classic 3x3x3 Rubik's Cube.

## Overview

This solver implements multiple search algorithms with varying trade-offs between optimality and computational efficiency. The architecture supports three distinct cube representations (3D array, 1D array, and bitboard) and leverages pattern databases for admissible heuristics in informed search algorithms.

## Key Features

### Multiple Solving Algorithms

- **Depth-First Search (DFS)**: Explores solution space depth-first with configurable maximum depth
- **Breadth-First Search (BFS)**: Guarantees optimal solutions but memory-intensive
- **Iterative Deepening DFS (IDDFS)**: Combines DFS space efficiency with BFS optimality
- **IDA\* (Iterative Deepening A\*)**: Uses corner pattern database heuristics for efficient optimal solving

### Cube Representations

Three implementation variants for performance benchmarking:

- **RubiksCube3dArray**: 3D array representation `[6][3][3]` - intuitive but higher memory overhead
- **RubiksCube1dArray**: Flattened 1D array `[54]` - reduced memory with calculated indexing
- **RubiksCubeBitboard**: Bit-level representation using `uint64_t` - most memory-efficient

### Pattern Database System

- **Corner Pattern Database**: Precomputed database storing optimal solutions for all corner configurations (88,179,840 states)
- **NibbleArray**: Space-efficient storage using 4-bit values per entry
- **Permutation Indexer**: Converts cube permutations to unique indices using combinatorial number system
- **Database Maker**: BFS-based generator for pattern databases with configurable depth limits

## Architecture

```
rubiks-cube-solver/
├── Model/
│   ├── RubiksCube.h              # Abstract base class defining cube interface
│   ├── RubiksCube.cpp            # Core operations (moves, printing, shuffling)
│   ├── RubiksCube3dArray.cpp     # 3D array implementation
│   ├── RubiksCube1dArray.cpp     # 1D array implementation
│   └── RubiksCubeBitboard.cpp    # Bitboard implementation
├── Solver/
│   ├── DFSSolver.h               # Depth-first search solver
│   ├── BFSSolver.h               # Breadth-first search solver
│   ├── IDDFSSolver.h             # Iterative deepening DFS
│   └── IDAstarSolver.h           # IDA* with pattern database heuristic
├── PatternDatabases/
│   ├── PatternDatabase.h         # Base pattern database class
│   ├── CornerPatternDatabase.h   # Corner-specific pattern database
│   ├── CornerDBMaker.h           # Database generation utility
│   ├── PermutationIndexer.h      # Indexing system for permutations
│   ├── NibbleArray.h             # Compact 4-bit array storage
│   └── math.h                    # Mathematical utilities
└── Databases/
    └── cornerDepth5V1.txt        # Precomputed corner database (depth 5)
```

## Technical Details

### Cube Model

The cube is represented with six faces (Up, Down, Left, Right, Front, Back) and six colors (White, Yellow, Green, Blue, Red, Orange). Each face has a 3x3 grid of colored cells. The standard solved configuration has each face showing a single uniform color.

### Move Notation

Standard Rubik's Cube notation is used:

- **F, B, U, D, L, R**: 90° clockwise rotation of Front, Back, Up, Down, Left, Right faces
- **F', B', U', D', L', R'**: 90° counter-clockwise rotations
- **F2, B2, U2, D2, L2, R2**: 180° rotations

### Hashing

Custom hash functions implemented for each representation to enable efficient state storage in unordered maps:

- `Hash3d`: Hashes 3D array representation
- `Hash1d`: Hashes 1D array representation
- `HashBitboard`: Hashes bitboard representation

### Pattern Database Generation

The corner pattern database maps each corner configuration to its distance from the solved state. Generation uses BFS from the solved state, storing minimum move counts for all reachable configurations up to depth 8. The database serves as an admissible heuristic for IDA\*.

## Installation and Setup

### Prerequisites

- C++ compiler with C++14 support (GCC, Clang, or MSVC)
- CMake 3.20 or higher

### Building the Project

```bash
# Clone the repository
git clone <repository-url>
cd rubiks-cube-solver-main

# Create build directory
mkdir build && cd build

# Configure with CMake
cmake ..

# Build the project
cmake --build .

# Run the executable
./rubiks_cube_solver
```

## Usage

### Basic Solving Example

```cpp
#include "Model/RubiksCubeBitboard.cpp"
#include "Solver/IDAstarSolver.h"

// Create a solved cube
RubiksCubeBitboard cube;

// Shuffle the cube with random moves
auto shuffleMoves = cube.randomShuffleCube(10);

// Initialize IDA* solver with pattern database
string dbPath = "Databases/cornerDepth5V1.txt";
IDAstarSolver<RubiksCubeBitboard, HashBitboard> solver(cube, dbPath);

// Solve the cube
auto solution = solver.solve();

// Print solution moves
for (auto move : solution) {
    cout << cube.getMove(move) << " ";
}
```

### Creating a Pattern Database

```cpp
#include "PatternDatabases/CornerDBMaker.h"

// Specify database file path
string dbPath = "Databases/myCornerDB.txt";

// Create database maker (0x99 is initial value)
CornerDBMaker dbMaker(dbPath, 0x99);

// Generate and store database (depth 8)
dbMaker.bfsAndStore();
```

### Comparing Solvers

```cpp
// Using IDDFS
IDDFSSolver<RubiksCubeBitboard, HashBitboard> iddfsSolver(cube, 7);
auto moves1 = iddfsSolver.solve();

// Using BFS (guaranteed optimal, high memory)
BFSSolver<RubiksCubeBitboard, HashBitboard> bfsSolver(cube);
auto moves2 = bfsSolver.solve();

// Using DFS (fast but not optimal)
DFSSolver<RubiksCubeBitboard, HashBitboard> dfsSolver(cube, 8);
auto moves3 = dfsSolver.solve();
```

## Performance Characteristics

| Algorithm | Optimality | Memory Usage | Speed    | Max Depth      |
| --------- | ---------- | ------------ | -------- | -------------- |
| DFS       | No         | Low          | Fast     | Limited (8-10) |
| BFS       | Yes        | Very High    | Slow     | Limited (6-7)  |
| IDDFS     | Yes        | Low          | Moderate | Medium (7-8)   |
| IDA\*     | Yes        | Low          | Fast     | High (13+)     |

**Recommendation**: IDA\* with corner pattern database provides the best balance for most use cases.

## Technologies Used

- **C++14**: Core language with STL containers and algorithms
- **CMake**: Build system and project configuration
- **Templates**: Generic programming for solver and representation flexibility
- **Bitwise Operations**: Efficient state representation and manipulation
- **Hash Maps**: Fast state lookup and duplicate detection
- **Graph Algorithms**: BFS, DFS, and heuristic search implementations

## Algorithm Complexity

- **State Space Size**: ~4.3 × 10^19 possible cube configurations
- **God's Number**: Any cube can be solved in ≤20 moves
- **Corner Database Size**: 88,179,840 states (8! × 3^7)
- **Pattern Database Storage**: ~42 MB (using 4-bit nibbles)

## Future Enhancements

- Edge pattern database for improved heuristics
- Kociemba's two-phase algorithm implementation
- Parallel solving using multi-threading
- GUI visualization of cube states and solutions
- Support for different cube sizes (2x2, 4x4, etc.)
- Move optimization and pruning strategies

## Contributing

Contributions are welcome. Areas of interest include:

- Performance optimizations
- Additional solving algorithms
- Enhanced pattern databases
- Documentation improvements

## License

This project is available for educational and research purposes.

## Acknowledgments

Built upon classical cube-solving algorithms and pattern database techniques from computational puzzle-solving research.
