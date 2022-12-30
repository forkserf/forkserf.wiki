# Four Seasons
With this option enabled, unique graphics will distinguish the four seasons Winter, Spring, Summer, Fall.  The graphical changes are a combination of land and tree graphics.  Currently buildings and other terrain objects do not change, though I am experimenting with adding snowfall in winter.

**Enabling FourSeasons option has no effect on gameplay other than graphics, unless AdvancedFarming is also selected**, which makes wheat farming follow the weather with realistic farming rules.  For more info see https://github.com/forkserf/forkserf/wiki/Advanced-Wheat-Farming

NOTE - the current season is not stored in savegames, so unfortunately it may cause some disruption in you farming if you save/load as it will revert to start of Summer.  I think I can make this persistent based on tick without requiring it to be saved in savegame files.  I am trying to avoid making any changes to the savegame format at this time to maintain compatibility with all versions of Freeserf/Forkserf

The default starting season for new games is always Summer, which has almost unchanged graphics from the default.  I may make this configurable at some point

Each season is divided into 16 subseasons which trigger incremental minor progression of tree sprites.

The time that it takes to progress between seasons and subseasons is currently hardcoded, but you can use hotkeys to force progression to the next season or subseason if you desire

## Seasonal graphics effects

### Summer
- unchanged from normal game graphics except that snow coverage on mountains is slightly reduced
![forkserf_summer](https://user-images.githubusercontent.com/45954803/201556055-bedd35cd-355a-49e7-a1f4-3897ab36b45a.png)


### Fall
- grass terrain becomes yellow-speckled
- snow coverage on mountains increases to default level
- deciduous trees' leaves change colors, becoming more colorful at first and then dull
![forkserf_fall1](https://user-images.githubusercontent.com/45954803/201556131-9fc82e84-e236-4947-b9bd-1ff432bee053.png)
![forkserf_fall2](https://user-images.githubusercontent.com/45954803/201556175-a3cdf98c-71a3-41f1-8ff5-95b473694568.png)


### Winter
- various terrain becomes more dull-gray colored and blue-ish
- nearly all map objects become more dull-gray colored
- snow coverage on mountains increases beyond the default level
- decidous trees begin to lose their leaves, eventually all become bare
![forkserf_winter1](https://user-images.githubusercontent.com/45954803/201556247-73014a89-2026-452c-a0e6-af76140f8f8d.png)


### Spring
- grass terrain returns to normal color like summer
- snow coverage on mountains decreases to default level
- flowers appear on Grass tiles, and then fade by mid spring.  These have no game effect and are not blocking
- deciduous trees begin to flower and sprout new growth, becoming fuller and eventually reaching normal summer state
![forkserf_spring_flowers](https://user-images.githubusercontent.com/45954803/210103810-20aa04ab-1d36-4c0d-8d7b-72fbbc50c9cd.png)





