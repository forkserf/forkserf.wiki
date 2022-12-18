### Fog of War available as of v0.4.3
![forkserf_fog_of_war](https://user-images.githubusercontent.com/45954803/208324471-27870a68-0bd4-4c5b-a0a1-799b795622eb.png)

### Overview
- Fog of War includes both Revealed and Visible tracking.
- Any map tiles that become visible are permanently revealed, allowing the player to see the terrain there but nothing else.
- The FogOfWar visibility is based on the player's military buildings, NOT their borders or serfs
- Each military building creates a certain radius of visibility: guard huts the least, towers more, garrisons more, castles most.
- Each military building creates an additional fixed radius of revealed tiles outside its visibility range, even if those tiles never actually became fully visible
- No game objects can be seen in areas that are Revealed but not Visible.  This includes trees, stones, junk objects, paths, buildings, borders, serfs.  The only exception is enemy Castles, which are always shown once Revealed for the first time.
- **When a new game is started with FogOfWar already enabled, the game will automatically place the castle for any Human players**

### Limitations & Cheat-prevention
- the AI does not experience FogOfWar at all, it can see everything as usual.  **However**, the current AI does not take any actions based on other player's faraway activities anyway.  It only considers enemies within a short distance of its own borders and so effectively has always been affected by FogOfWar.  This makes it a bit more fair, actually.
- The primary reason for not drawing _terrain_ objects is so that trees and stones do not suddently disappear from view and give away enemy positions in Revealed territory.
- Enemy buildings cannot be selected for attack if they are not currently Visible.  They likely will be visible if they are within attack range anyway, this is mostly to prevent cheating by "finding" enemy buildings by clicking on them
- Enemy Diggers levelling terrain for large buildings will unfortunately be visible in Revealed areas.  Preventing this is difficult without maintaining a separate map state and tile cache

### Internal Mechanics
- The internal representation of visibile and revealed states is stored in a bitfield in the upper bits of the 'owner' integer, which is 32bit but normally only has up to five values: -1 (unowned), and 0-3 for Player0-3
- The Revealed map tiles are NOT yet persistent in save games and are lost on game load.  This is likely easy to fix, but will make savegames no longer backwards compatible.  I am okay with losing backwards compatibility, I just haven't gotten around to it yet

### Enabling/Disabling
- Press 'f' to toggle FogOfWar, or select it in the advanced Game Options screen (on page2 in v0.4.3)
- When a game is loaded, FogOfWar may not be on by default but it can be turned on and work normally, it will not Reveal the entire map.  Rather, it will perform a single initialization where it will determine Visible/Revealed state for all players across the entire map, based on their military buildings
- When a new game is started and FogOfWar is not already enabled it can be enabled any time just like described above for game-load

### Auto-Place Castle
- When a new game is started and FogOfWar IS already enabled, the game will automatically place the castle for any Human players just like it does for AI players.  It will find a place with a reasonable amount of nearby resources & mountains, slowly lowering its standards if a great place is not found, and will eventually throw an exception if no acceptable place could be found at all.  Note that this auto-placement does not consider hidden resources such as minerals in mountains or fish, but it does consider mountains and lakes as desirable.  In the future, it will be possible to disable this auto-placement if desired and let the Human player blindly choose one of the eligible castle positions on the blacked-out map

### Minimap & Map Preview
- FogOfWar is shown on the minimap exactly as on the main game
- If FogOfWar is enabled while the Game Init dialog box is open, the minimap preview will be hidden but it will still correctly reflect the current map settings.  If you want to see the map, wait to turn on FogOfWar until the game is started

### Future Plans
- _Ideally_ FogOfWar would save the last known state of the map for Revealed tiles and show that, including the state of the objects on the map at that time, and update the state when next visible.  This is more difficult to code because it requires maintaining a "known map" for each player and drawing Revealed-but-not-Visible tiles based on that state.  This would also mean preventing Digger-changing-terrain-height from being visible in Revealed areas
- FogOfWar will be made persistent to save/load, I am okay with breaking compatibility with older/other versions
- It might be possible to make FogOfWar blocked by terrain height, objects, but it might not actually look or play better.  Probably not worth it
- It would be neat if serfs could also generate their own visibility, but it would likely be a large performance hit even if only serfs near the players own borders were tracked.  
- Being able to send out a serf or knight or boat to explore outside the players own borders is a vague future plan.  I understand Settlers2 has something like this, I will have to go play it and see how they implement it