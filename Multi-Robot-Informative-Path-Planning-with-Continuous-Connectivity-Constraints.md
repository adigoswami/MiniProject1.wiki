*By Ayan Dutta, Anirban Ghosh, and O. Patrick Kreidl*

[Return to main page.](https://github.com/adigoswami/MiniProject1/wiki/Mini-Project-1#covered-papers)

Multi-robot informative path planning (MIPP) is a practical yet computationally challenging problem. The goal is to plan n collision-free robot paths, which maximizes the information collected. Finding an optimal solution for the MIPP problem is known to be NP-Hard. Communication constraints further complicate this problem. One such constraint is continuous connectivity where the robots are required to explore a certain region while maintaining a connection among themselves while exploring. Usually, the collected information is shared with a fixed or a mobile base station directly or in a multi-hop fashion. The base station decides the next set of disjoint locations for robots to visit. This paper uses a mobile base station, which is a robot with powerful processing and storage capabilities. Applications of this problem include surveillance, search and rescue missions, etc.

The paper’s primary contributions are as follows:
    • To use to concepts of bipartite matching for multi-robot information collection while avoiding inter-robot collision; and
    • an integer programming formulation which is 
        ◦ experimentally shown to yield effective solutions in scenarios with up to 10 robots within a reasonable time and 
        ◦ theoretically proved to be a deadlock and livelock free.

Earlier work includes the use of Gaussian Processes to the model environment and underlying spatial information. Proposals included a branch-and-bound based budgeted path planning technique to solve the problem. Theoretical approximation guarantees for this algorithm is shown by exploiting the submodularity property of mutual information. 

Connectivity constraints can be primarily classified into three types: continuous, periodic, and recurrent.
    • In continuous connectivity, the robots must remain connected in a network throughout the exploration process.
    • In periodic connectivity, the robots are to form a connected network after every t time units.
    • In recurrent connectivity, the robots are required to form a connected network only when a robot collects new information from the environment.

In this paper, the bipartite graph matching technique is used to solve MIPP while continuous connectivity constraint is imposed using another graph-theoretic concept – minimal node separators.

The problem setup includes n robots in the environment equipped with a data-collecting sensor – camera. Robots form a connected network such that each can communicate directly or via other robots (multi-hop fashion). The set of locations are called the points of interest (POI). Every robot has fixed budget B which indicates the number of poi’s it can visit. VP is the list of visited locations (poi) and UP is the list of not-visited locations which all are recorded and maintained in some data structure by the base station. The path is pi: a list of poi that it has visited during the exploration process. The objective is to follow maximum informative paths such that path length is at most B.

Using the Gaussian process on the informative locations (poi) entropy maximization is done to find the unvisited locations in the environment that contain the highest amount of uncertainty. Good entropy can be obtained based on a subset of VP (visited poi) which reduced the computational complexity.

Under Bipartite graph formulation, staying in the current location for a long time will prevent the other robots to explore further due to the connectivity constraint. Also, visiting already visited poi only incurs energy and time cost without any information gain. Therefore, the robot is penalized for doing any of these activities. To achieve maximum informative paths maximum weighted bipartite matching problem is solved and consequently matching’ with maximum weights are selected.

To find maximum weighted matching integer programming is used. Each robot has to go to some point. Each point can have at most one robot. Constraints are used for the maximum bipartite matching such that each robot node is connected to at most one poi and each poi node in G appears at most one time in the final matching.

The poi nodes present in the final matching are the only nodes present in the induced connectivity graph. If a node pair is connected, then at least one vertex from the node separator is also present in order to indicate the existence of a path between the vertices. Then paths are allocated to robots such that robots will avoid inter-robot collisions, never fall into a deadlock,  never fall into a livelock.

In the simulation, results are directly in correlation with the number of robots. The average root-mean-square error increased from 0.4998 to 0.619 when the number of robots was n = 2. But for n = 10, the RMSE increased negligibly from 0.568 to 0.589. However, no drop in RMSE is observed when n is increased.

The results show that using this approach the robots were able to closely model the ground-truth spatial phenomena and produced a low error in predicting unvisited locations’ information measurement.

Though future tests are yet to be performed which shall evaluate this algorithm in an environment with unknown obstacles or unreliable communication links or extend it to aerial navigation problems.
