## Authors
* Aditya Goswami
* Lambros Mertzanis

## Introduction
This page is a summary of five papers about _path planning_ from the ICRA conference of 2019.

All these papers involve multiple robots (also known as agents) working together for a common goal. Such a goal could be:
* Inspecting infrastructure such as a water dam for damage due to corrosion.
* Monitoring a large farm for spots where pesticide needs to be applied.
* Detecting the source of a wildfire.
* Rescuing a skier trapped in the snow.
* Searching for survivors after an earthquake.
* Moving objects freely around a factory without being limited to fixed assembly line positions.

In the case of a single robot, these problems are either solved or their solution depends on advancement in other research areas such as computer vision and kinematics. The multi-robot case suffers from the curse of dimensionality which mandates a need for novel creative solutions. In terms of time complexity, most of these problems are NP-hard. This implies that optimal solutions can be found in a timely manner only when utilizing a very small amount of robots, typically less than 10. Alternatively, one can resort to approximate solutions that are attractive when tight approximation bounds can be proved. The specialization can break the curse of dimensionality. Many NP-hard problems have specific subcases that have optimal polynomial solutions. The interesting research challenge is to set the right assumptions and build a model that generates polynomial algorithmic problems that answer important practical questions.

A vital sub-area of path planning that strongly relates to the papers summarised here is coverage. Robots are equipped with sensors. These sensors have a limited range and hence at any given moment they can only collect data from a small area in their vicinity. But the robots need to cover a much larger area. How can the robots coordinate their movements in order to cover the entire area as fast as possible? This is the fundamental decision making question that connects the papers included in this summary. Arguably, none of these papers is truly groundbreaking. Nonetheless, they all are noteworthy because each of them adds a unique flair to the problem of coverage by offering a meaningful improvement to a different aspect of the problem.

## Covered papers
(Click on each paper to see its summary.)
* ["Turn-minimizing multirobot coverage." by Isaac Vandermeulen, Roderich Groß, and Andreas Kolling](<https://github.com/adigoswami/MiniProject1/wiki/Turn-Minimizing-Multirobot-Coverage>)
* ["PRIMAL: Pathfinding via reinforcement and imitation multi-agent learning." by Guillaume Sartoretti, Justin Kerr, Yunfei Shi, Glenn Wagner, TK Satish Kumar, Sven Koenig, and Howie Choset](<https://github.com/adigoswami/MiniProject1/wiki/PRIMAL:-Pathfinding-via-Reinforcement-and-Imitation-Multi--agent-Learning>)
* ["Coordinating multi-robot systems through environment partitioning for adaptive informative sampling." by Nicholas Fung, John Rogers, Carlos Nieto, Henrik I. Christensen, Stephanie Kemna, and Gaurav Sukhatme](<https://github.com/adigoswami/MiniProject1/wiki/Coordinating-Multi-Robot-Systems-through-Environment-Partitioning-for-Adaptive-Informative-Sampling>)
* ["Multi-robot informative path planning with continuous connectivity constraints." by Ayan Dutta, Anirban Ghosh, and O. Patrick Kreidl](<https://github.com/adigoswami/MiniProject1/wiki/Multi-Robot-Informative-Path-Planning-with-Continuous-Connectivity-Constraints>)
* ["Coverage of an Environment Using Energy-Constrained Unmanned Aerial Vehicles." by Kevin Yu, Jason M. O’Kane, and Pratap Tokekar](<https://github.com/adigoswami/MiniProject1/wiki/Coverage-of-an-Environment-Using-Energy-Constrained-Unmanned-Aerial-Vehicles>)

## Conclusion

Robots can't turn instantly. So the path's length and the number of turns affect the time taken by the robot to follow a path. So Paper 1 minimizes the number of turns by dividing the environment into long ranks: ones along the perimeter and others inside, oriented horizontally or vertically. This strategy reduced turns by 6.7% and the coverage time by 3.8% on average.

Despite knowing only the local information, PRIMAL (Pathfinding via Reinforcement and Imitation Multi-Agent Learning) planner showed on-par performance, and even outperform state-of-the-art MAPF planners in some cases (even though MAPF planners have access to the whole state of the system). The robotic system could benefit from the online, local-information-based MAPF approach proposed in Paper 2.

Paper 3 describes a multi-robot coordination approach for online informative sampling. This approach utilizes entropy reductions and maximization of expected information gained per distance traveled is implemented using a utility function. The simulation results show a faster rate of information gain mirroring lower entropy in gaussian process model.

Paper 4 offers a solution for the multi-robot informative path planning (MIPP) problem under continuous connectivity constraint by using an integer program. Taking advantage of two graph-theoretic concepts: bipartite graph matching and minimal vertex separators, this paper aims to provide paths to robots that are collision-free and maximally informative while imposing connectivity constraints on their locations. Results show that his approach was able to closely model the ground-truth spatial environment.

In paper 5, an algorithm is presented for optimal coverage of boustrophedon cells with an energy-limited UAV. Accompanied by a UGV that acts as a mobile charging station for the UAV and helping it to reach other sites without depleting its energy. 

Planning and Decision-making are critical components of autonomy in robotic systems. These components are responsible for making decisions that range from path planning and motion planning to coverage and task planning to take actions that help robots understand the world around them better. And that’s why these two are co-related. All these papers have dealt with problems pertaining to coverage, exploration, path planning (coordination) under constraints, etc. Their one common objective is to achieve autonomy which further helps in decision-making in complex scenarios where the situation can be time-sensitive or some depending on some other parameter. 

To conclude, all of the above-mentioned problems are one or the other way connected to decision-making since all of these falls under the umbrella of achieving autonomy in the robotic system.