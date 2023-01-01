Because of the ability to create large impassible waters, it becomes possible to have essentially unreachable enemy buildings that are within attack range, which results in knights being stuck in free walking attacking state forever.

This is an attempt to prevent that, the game will now verify that a path can be found in a reasonable number of steps in order for a given military building to be eligible to send knights to the attack.

Note that the knights attacking may not take the solution route as they use free walking logic which is more random and so they could still become stuck, however it is simply a sanity check which I think will catch most cases

example of debug view, showing simple path check succeeding
![forkserf_check_freewalking_path_before_attacking](https://user-images.githubusercontent.com/45954803/210182788-1894123b-733e-4ae4-8320-7ed72e519f37.png)
