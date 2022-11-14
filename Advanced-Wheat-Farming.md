# Advanced Wheat Farming

NOTE - this requires that the game option 'FourSeasons' be enabled, providing unique Winter/Spring/Summer/Fall graphics.  It is probably possible to make it to work without FourSeasons, but it would be confusing if you cannot tell what season it is in terms of wheat farming, plus I haven't bothered testing without it.

NOTE - with AdvancedFarming on pig farming is actually nerfed slightly because the wheat farming changes significantly reduce wheat farm output, and because I discovered that the default behavior of pig farms is to require little to no wheat!  they either only ever use one unit of wheat when first created, or supposedly use more very very slowly in the original game code (and Freeserf, I guess).  This is implemented by reducing the chance for new pigs to spawn when AdvancedFarming is enabled.  A limited test shows that a pig farm outputs about 2/3 as much food as a wheat farm with AdvancedFarming on

NOTE - the current season is not stored in savegames, so unfortunately it may cause some disruption in you farming if you save/load as it will revert to start of Summer. I think I can make this persistent based on tick without requiring it to be saved in savegame files. I am trying to avoid making any changes to the savegame format at this time to maintain compatibility with all versions of Freeserf/Forkserf

### For background, here is the way the original game wheat farming works:

- Farmer randomly chooses a spot within range of his farm and either sows or harvests.  He does this a few times in succession then takes a break for a while before repeating
- if the spot is a mature field, he will harvest it.  This generates one unit of wheat and DOES NOT DESTROY THE FIELD.  It can be harvested again until it expires.  It doesn't matter what player or farm owns the field, farmers can harvest fields sowed by other farms or owned by other players if they are within range.
- if the spot can support a new field, he will sow it
- fields grow and expire based entirely on time passed, though a special check ensures a field cannot expire while being actively harvested

### The progression of fields internal to the game follow these 12 stages:
- ObjectSeeds0        # a freshly sown field
- ObjectSeeds1
- ObjectSeeds2
- ObjectSeeds3
- ObjectSeeds4
- ObjectSeeds5
- ObjectField0 
- ObjectField1
- ObjectField2
- ObjectField3
- ObjectField4
- ObjectField5        # a field eligible for harvest
- ObjectFieldExpired  # a spent field, eligible for replanting

### To make wheat farming a bit more realistic, and to make it less obviously superior to pig farming, Advanced Farming changes the way fields are sown and harvested.

According to my limited research on wheat farming, wheat takes about 1.5 seasons of growth to mature.  It may be planted in spring and harvested in summer/fall, and/or may be planted in fall/winter, becomes dormant for the colder part of winter, and then resume growing and be harvested the following spring.  Unharvested ripe wheat will spoil if left too long.  Seeds cannot be started in summer because it is too hot.

- Seeds0-5 (first 6 stages) remain static in Winter, but they will resume growing in Spring
- Unharvested mature or near-mature Fields0-5 all expire by mid-Fall
- Very young Seeds0-1 die in Summer from heat

- Farmer will not sow in late-spring, nor summer, nor winter
- Farmer will only sow in early-mid spring, and anytime in fall
- Farmer will harvest any time mature fields are within reach
- Farmer will always prioritize harvesting over sowing new fields
- This means farmer will stay in his building the entire winter, because there is nothing to harvest or sow
- Harvested fields are destroyed immediately, resulting in a single unit of grain per field