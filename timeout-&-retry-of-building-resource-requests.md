more detail here:  https://github.com/freeserf/freeserf/issues/490

Basically, the game has a queue of requested resources for each building that consumes resources - either for construction or during normal operation.

Sometimes the resources get lost (for unknown reasons, bugs?) or simply are piled up at some congested flag and seem to never arrive.  This effectively breaks the building.  The work-around for this is to set a timer for every resource request (roughly based on the distance from the source building) and if it isn't received in a reasonable amount of time requested it again.

This results in some additional excess resources being delivered, but it isn't really a big deal.  