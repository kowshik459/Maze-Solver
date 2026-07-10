# Maze Solver & Generator

A browser-based maze visualization tool that lets you generate random mazes or create your own, then watch different pathfinding algorithms solve them step by step. The project was built to better understand how graph traversal and shortest-path algorithms work through interactive visualization.

Built using **HTML, CSS, and JavaScript** without any external frameworks.

---

## Features

- Draw custom mazes by placing walls directly on the grid
- Generate random mazes using multiple generation algorithms
- Visualize pathfinding algorithms with smooth animations
- Compare how different algorithms explore the same maze
- Move the start and destination nodes interactively
- Responsive grid layout that works across different screen sizes

---

## Pathfinding Algorithms

- Breadth-First Search (BFS)
- Bidirectional BFS
- Greedy Best-First Search
- Dijkstra's Algorithm
- A* Search

---

## Maze Generation Algorithms

- Randomized Depth-First Search
- Prim's Algorithm
- Kruskal's Algorithm
- Wilson's Algorithm
- Aldous-Broder Algorithm
- Recursive Division

---

## Tech Stack

- HTML5
- CSS3
- JavaScript (ES6)

---

## Project Structure

```
Maze-Solver/
│── index.html
│── css/
│   ├── style.css
│   ├── menu.css
│   └── ...
│
│── js/
│   ├── maze_generators.js
│   ├── maze_solvers.js
│   ├── visualizer.js
│   ├── menu.js
│   └── script.js
│
└── README.md
```

---

## Running the Project

Clone the repository:

```bash
git clone <repository-url>
cd Maze-Solver
```

Open `index.html` directly in your browser.

## How It Works

- **maze_generators.js** contains the maze generation algorithms.
- **maze_solvers.js** implements all pathfinding algorithms.
- **visualizer.js** controls the animation and visualization of algorithm execution.
- **menu.js** and **script.js** handle user interactions and grid management.
- The CSS files manage the layout, grid styling, and interface.

---

## What I Learned

Developing this project helped me gain practical experience with:

- Graph traversal and shortest-path algorithms
- Maze generation techniques
- JavaScript DOM manipulation
- Event-driven programming
- Interactive visualization
- Algorithm animation and performance optimization

---

## Future Improvements

- Adjustable animation speed
- Weighted maze support
- Additional pathfinding algorithms
- Mobile-friendly controls
- Performance improvements for larger grids

---

## Preview

You can generate a maze, choose any supported pathfinding algorithm, and watch the visualization in real time to compare how each algorithm explores the grid and reaches the destination.

---

If you have suggestions or ideas for improving the project, feel free to open an issue or submit a pull request.