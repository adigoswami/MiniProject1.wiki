*By Kevin Yu, Jason M. O’Kane, and Pratap Tokekar*

Unmanned aerial vehicles (UAV) cannot perform tasks that take longer than 30 minutes because of their short lasting batteries.
Setting up fixed charging station is terribly wasteful because the UAV has to constantly fly back and forth between the station and the area of interest. A solution to that is to mount the charging station on top of a unmanned ground vehicle (UGV) that can follow the UAV around. Thus whenever the UAV is about to run out of battery, all it has to do is fly downwards and land on the UGV. This paper applies this technique to the coverage problem.

When thinking about minimizing the coverage time, one should take into account not only the flight time but also the charging time and the landing and take off times that each charging session mandates. So this problem boils down to deciding at which points during the coverage mission to recharge and for how long each time. The area that needs to be covered is decomposed into boustrophedon cells using techniques from prior work. Each cell is a straight line and the UAV can land and take off only at the edges of a cell (either the beginning or the end).


[Return to main page.](https://github.com/adigoswami/MiniProject1/wiki/Mini-Project-1#covered-papers)