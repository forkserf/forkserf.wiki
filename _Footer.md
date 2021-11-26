
The original AI is like:
Almost every tick: Get a random position on map and calculate priorities for this position (eg. if it is own land or the number of trees around for woodcutter)
Tick A: Calculate all stuff the computer currently has (goods, settlers, buildings, goods that buildings need, military)
Tick B: Handle settings based on calculations done before
Tick C: Handle all buildings (depends on type)
Tick D: Handle building a new building or a flag for geologist or a new path for a flag (depends entirely on the random position)
Tick E: Handle demolition of buildings (again: depends on type)
Tick F: Handle attack (if random position is at an enemy building)
Some actions do run more often so it is not always this order
But one action per tick (frame)