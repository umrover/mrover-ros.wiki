**Context**: [URC rules](https://urc.marssociety.org/home/requirements-guidelines) say that there may be obstacles in the way while traversing to the second object (the water bottle).

> The second object may have obstacles in the way that require autonomous avoidance.

**Problem**: We currently have a failure detection and recovery state but some obstacles may not be easy to recover from, and it would be better to just avoid them in the first place.

**Solution**: We will create a new search state for obstacle avoidance search. This search will initially follow the same search pattern as the regular search state, a spiral search. But if there is an obstacle we need to avoid, we will find the minimum cost path around the obstacle and back to the search spiral taking into account the data from the costmap and the distance to return to the spiral. 

<img width="245" alt="image" src="https://github.com/umrover/mrover-ros/assets/101608185/5bacda4a-89bf-44ca-abea-cc0c0235bd1d">
<img width="290" alt="image" src="https://github.com/umrover/mrover-ros/assets/101608185/bab2201f-082f-4ee2-9c44-de88bb2474bf">

To be able to use the local costmap provided to us by perception, we will need to create a global costmap that is based in the map frame and stitch the local costmap to the global one. We will do this by updating observations in the global cost map with observations from our transformed local cost map.

To calculate the minimum cost path, we will follow an algorithm. The current proposed algorithm is the following A* algorithm: f(n)=g(n)+h(n)

f(n) = total estimated cost of path through point n <br />
g(n) = cost so far to reach point n using costs in the local cost map <br />
h(n) = distance from n to next obtainable point on search spiral (goal) <br />

Path from edge of local cost map to search pattern is just a straight line

**Interface**: We are provided a local 2D cost map from perception. It will be an NxM matrix with float values, where N and M are configurable.

**Rough Steps**:
1. Learn how the new state machine library works. The code will be merged into master once it is reviewed, but for now you can look at the code in the ['ankithu/state-library'](https://github.com/umrover/mrover-ros/tree/ankithu/state-library) branch. The new files for the library are in src/util/state_lib and the updated states are in src/navigation. Some other examples of how to use the library are in test/util/state_lib.
2. Review proposed minimum cost path formula (A*) and confirm this is the best way of finding the minimum cost path. Do some research checking that this A* algorithm works, or if some functions need to change, or if a completely different formula/method should be used. This can be done by creating a small sample program and running the A* algorithm on fake data, and/or by researching other common formulas for finding the minimum cost path. [Here](https://youtu.be/aKYlikFAV4k?si=igrf7sL-hWC1s2Eg) is a video that gives an overview of the A* algorithm and some example code. There are 3 parts in this series, feel free to watch to get a better understanding of the algorithm.
3. Think about adding a new search state that includes obstacle avoidance. We would use this state just for when we are searching for the water bottle. We can begin creating an outline of this state. A document has been created in the ENGIN|MRover/Software/Auton/New States folder in the shared drive for this outline. Make sure to reference the current SearchState when planning this new state.

More to be added…
