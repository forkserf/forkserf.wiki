basically, there are a bunch of loops named update_XXX that iterate over Serfs, Buildings, Flags, Inventories.  These sometimes delete things or otherwise invalidate their iterator, crashing the game or causing problems.

Mainly @p1plp1 contributed a new loop style that I am using all over now to avoid these issues, it appears to work fine and is very stable