 Project Structure
search.py
Contains core implementations of fundamental search algorithms:

Depth-First Search (DFS)

Breadth-First Search (BFS)

Uniform Cost Search (UCS)

A* Search with heuristics

searchAgents.py
Contains various Pacman agents and search problem definitions:

SearchAgent: Configurable agent to run DFS, BFS, UCS, or A* on PositionSearchProblem

CornersProblem: Search problem to visit all four corners of a maze

FoodSearchProblem: Search problem to eat all food dots

Heuristics: Manhattan, Euclidean, and custom maze-based distance heuristics

🚀 How to Run
You can run the project using the following command formats:

bash
Copy
Edit
python pacman.py -p SearchAgent -a fn=bfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=ucs
python pacman.py -l bigMaze -z .5 -p SearchAgent -a fn=astar,heuristic=manhattanHeuristic
python pacman.py -l mediumCorners -p AStarCornersAgent
Make sure util.py and game.py are available, as these are required dependencies.

🔍 Features
Implements graph-based pathfinding with cycle detection using sets

Allows testing and comparing different search strategies

Supports maze distance calculations for heuristics

Encourages custom problem/agent creation for experimentation

👩‍💻 Author Contributions
Code for search algorithms (dfs, bfs, ucs, astar) was implemented by Shivapriya based on UC Berkeley's Pacman AI Project framework.

📚 Attribution
This project is based on UC Berkeley's CS188 Pacman AI Projects.
Original framework and autograders were created by John DeNero, Dan Klein, Pieter Abbeel, et al.
