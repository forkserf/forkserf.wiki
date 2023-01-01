Because of the ability to create large impassible waters, it becomes possible to have essentially unreachable enemy buildings that are within attack range, which results in knights being stuck in free walking attacking state forever.

This is an attempt to prevent that, the game will now verify that a path can be found in a reasonable number of steps in order for a given military building to be eligible to send knights to the attack.  Also, the "convolution ratio" will be checked, if the route found is more than 3x as long as a perfectly straight route would be, the route will be rejected.  The more convoluted the route the less likely the knights will be able to navigate it.  It might be good to instead have a warning popup saying "knights are unlikely to reach destination and may never return, are you sure you want to attack?"... but not sure

Note that the only meaningful thing that blocks knight for this calculation are water tiles, though it also considers buildings and stone piles.  Any blocking Serfs aren't included in the check, and any tile a serf can normally walk through is passible including trees, enemy lands, roads, flags. 

Note that the knights attacking may not take the solution route as they use the game's special free-walking logic which is more random and so they could still become stuck, however it is simply a sanity check which I think will catch most cases

### example of debug view, showing simple path check succeeding
![forkserf_check_freewalking_path_before_attacking](https://user-images.githubusercontent.com/45954803/210182788-1894123b-733e-4ae4-8320-7ed72e519f37.png)

### example of an attack target that would normally be possible, but is rejected for being far too convoluted.
If the knights are actually sent, a few will eventually arrive, but they go backwards, opposite ways, some maybe got lost?  It is messy and seems like a bug.  Note that this how the original game does it, but in the original game water regions are much smaller so the chance of this happening is small.
![forkserf_check_freewalking_path_before_attacking_REJECTED](https://user-images.githubusercontent.com/45954803/210187128-860fabc2-bfb4-4da3-87d8-14999302f611.png)

