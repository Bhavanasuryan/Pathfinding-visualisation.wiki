Welcome to the Pathfinding-visualisation wiki!

This Pathfinding Visualization project demonstrates how various pathfinding algorithms can be applied to find the shortest path on a grid-based environment. The project allows users to visualize how algorithms such as A*, Dijkstra, and Breadth-First Search (BFS) search for a path between a start point and an end point, while navigating around obstacles.

The visualization helps users understand the inner workings of each algorithm by dynamically showing the exploration process, marking visited nodes, and displaying the final path once it is found. This project is particularly useful for learning about algorithmic problem-solving, grid-based searches, and computational efficiency in pathfinding.

Key Features:

Grid Representation: The entire environment is represented as a grid of cells, where each cell can either be free (walkable), an obstacle, or part of the path.

Interactive UI: Users can interact with the grid by clicking to place obstacles, set the start and end points. This interaction allows for a customizable environment to test the algorithms.

Multiple Pathfinding Algorithms:
A* (A-star): A heuristic-driven algorithm that calculates the shortest path by evaluating both the cost from the start and the estimated cost to the end (using the Manhattan distance heuristic).

Dijkstra’s Algorithm: An algorithm that explores all nodes based on their distance from the starting node. It does not use any heuristics and guarantees finding the shortest path in a weighted grid.

Breadth-First Search (BFS): A simple algorithm that explores all neighbors level by level and guarantees the shortest path in an unweighted grid.

Path Visualization: As the algorithms run, nodes are color-coded to show their state—such as nodes that have been visited, nodes that are being processed, and the final path.

Real-time Visualization: The algorithms are visualized in real-time, so you can see the progression of the search step by step.