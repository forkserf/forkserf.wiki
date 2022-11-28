more detail here:  https://github.com/freeserf/freeserf/issues/490

Basically, the game has a queue of requested resources for each building that consumes resources - either for construction or during normal operation.

Sometimes the resources get lost (for unknown reasons, bugs?) or simply are piled up at some congested flag and seem to never arrive.  This effectively breaks the building.  The work-around for this is to set a timer for every resource request (roughly based on the distance from the source building) and if it isn't received in a reasonable amount of time requested it again.

This results in some additional excess resources being delivered, but it isn't really a big deal.  The extra resources are used normally by the building if possible

If a resource is delivered that cannot be used by the building, such as a plank or stone meant for construction of a building that has already completed construction, the resource will be rejected (put back on the building flag) instead of destroyed so it is not wasted.