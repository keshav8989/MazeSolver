# Maze Solver

A C++ implementation of a Maze data structure using graphs with four pathfinding algorithms. The implementation of the data structure aims to be memory efficient. The code is designed to be easily adaptable to read and solve mazes of any format (for example from a file or through an image). Four pathfinding algorithms are implemented: Depth First Search, Breadth First Search, Dijkstra and A*.

## How is the maze built?

The Maze class aims to minimize the number of Vertexes needed to store the maze. Vertexes are built only at cells where path decisions need to take place to reduce the number of iterations using any pathfinding algorithm. Between Vertexes exist Edges. Each Vertex has a maximum of four Edges. Edges store the Vertex they lead to and the distance to the Vertex. In the case where a Vertex has fewer than four Edges, Edges lead to a nullptr. Each Vertex will have at least one edge that points to another Vertex. Shown below in Blue are Vertexes built for this maze. Additionally, to aid in displaying the path such as by coloring in pixels or printing path to file, the Edge class, shown below in Orange, stores coordinates (row/column integers) that exist along straight lines in a list.

![](https://github.com/JeremyDsilva/MazeSolver/blob/master/maze%20image.JPG)

## How to Run

### Requirements
- A C++ compiler supporting C++14 or later (e.g. g++ via MinGW on Windows, or g++ on Linux/macOS)

### Steps

**1. Navigate to the example folder:**
```
cd example
```

**2. Compile:**
```
g++ -std=c++14 -o driver driver.cpp
```

**3. Run:**
- On Windows (PowerShell):
```
.\driver.exe
```
- On Linux/macOS:
```
./driver
```

### Using the Menu

```
1.Load Maze
2.Find Path
3.Exit
```

**Loading a maze:**
```
Enter option: 1
Enter file name: testcases\one.in        (Windows)
Enter file name: testcases/one.in        (Linux/macOS)
Do you want to use the default start and end positions[y/n]: y
```

**Finding a path:**
```
Enter option: 2

1)dfs
2)bfs
3)dijkstra
4)A *
Enter option: 2
```

The maze will print with each step of the path numbered sequentially (`1 2 3 ... 9 A B C ...`) so you can trace the exact route from start to end. Below the maze, the program also prints the total number of iterations and the coordinates of every cell in the path.

**Note:** `animate.cpp` is a separate Windows-only animation demo — do not compile it together with `driver.cpp`.

## Usage (as a Library)

Download the `src` folder and include `MazeSolver.h` into your project:

```cpp
#include "MazeSolver.h"
```

### Building the Maze based on your format

You will need to build a class that inherits the `IMazeReader` class to read the maze based on your format. The `IMazeReader` class has two virtual functions:

```cpp
virtual void isVertex(int row, int column, bool & top, bool & down, bool & left, bool & right, bool & isGoal) = 0;
```

The function `isVertex` takes in a row and column position of a cell in your maze as arguments, along with four booleans representing the directions of movement possible at that cell, and `isGoal` representing the start or end points.

```cpp
virtual void setSize(size_t & row, size_t & col) = 0;
```

This function should set the row and column size of your maze.

To build your maze, pass your `IMazeReader` to `Maze::setMaze`:

```cpp
Maze maze;
MazeStringReader msb;
maze.setMaze(msb);
```

### Path Finding

Four pathfinding algorithms are implemented: Depth First Search, Breadth First Search, Dijkstra and A*. To find a path:

```cpp
DepthFirstSearch dfs;
dfs.findPath(maze.maze_begin(), maze.maze_end());
```

Access the vertex path:

```cpp
list<Vertex*> path = dfs.getPath();
```

Access the full coordinate path (every cell, including intermediate cells between vertices):

```cpp
list<Coordinates> cord = dfs.getCordinatePath();
```

A* is implemented using Manhattan distance. To add your own pathfinding algorithm, inherit the `Path` class.

## Path Display

When `printPath` is called, every cell along the path is labelled in order:
- Steps 1–9 are shown as `1` to `9`
- Steps 10–35 are shown as `A` to `Z`
- Steps 36–61 are shown as `a` to `z`
- Steps beyond 61 are shown as `+`

This makes it easy to trace the exact route and order the pathfinding algorithm took through the maze.

## Additional Notes

### Start and end position

If `IMazeReader::isVertex` does not set start and end goals (by setting `isGoal` to true), they are set automatically based on the first and last Vertexes stored in the Maze. If `isGoal` is set to true for more than two positions, the start position is the first Vertex set as a goal and the end position is the last. Vertexes are always built at positions where `isGoal` is set to true.

### Further Improvement

When building the maze, `Maze::setMaze` minimizes building Vertexes along straight paths. However, the number of Vertexes could be further reduced — for example, where a Vertex having three Edges connects to a Vertex having a single Edge. Vertexes are also not minimized in cases where large empty spaces are present.

Other improvements include adding more pathfinding algorithm implementations.
