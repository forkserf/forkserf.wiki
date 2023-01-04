because the original game doesn't seem to actually have any pathfinding, it instead relies on step-by-step "am I getting closer to the target?"  while freewalking, and when a large obstacle such as a lake is encountered the game cannot tell which way around is faster, so it just picks one and sometimes sends the serf the long way around.

the fix is to detect when a large water obstacle that puts a serf into "follow the edge" pattern, and run a pathfinder check.  Force the serf
to follow the shortest way around

example of this in action, a fisherman left his hut towards a chosen fishing spot (red) which is across the lake.  He walks straight towards the pos but encounters the edge of the lake.  The freewalking logic chooses the wrong way to go (cyan) and instead the new logic sends him on the best way (magenta) based on the pathfinding best path found (white line)
![forkserf_corrected_freewalking_logic_with_pathfinder](https://user-images.githubusercontent.com/45954803/210490608-41a203d4-4b3b-49f4-9c6e-ef21abb1a56e.png)



Further, the three serf huts that result in freewalking states - Fisher, wheat Farmer, and Lumberjack will do a pathfinding check prior to exiting their building to work, and if the pos is more than 20 tiles-by-pathfinder away, it will choose a new pos instead.
