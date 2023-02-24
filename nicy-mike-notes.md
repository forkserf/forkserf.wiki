### misc 
* no morale diff in gold stored in Inventory vs in military buildings
* settlers 2 promotion system works like I had suggested? that promoting knights consumes gold?
* about why geologists sometimes go home without checking any spots: "The geologist searches eight times on random positions to find a spot in a mountain. If he does not find a spot he will go home without doing anything."
* fish: yes, there is a small chance (of fish regenerating), and a small chance a fish will move to a position next to him
* how fast serfs born depending on birth rate slider setting: "calculations are more complex but I guess its 10s for 100% and 30s for 0%"
* "Information about delivering goods:
Every stock (also castle) has only two slots for goods to put out. Also if a settlers wants to leave the stock, the goods have to wait until all settlers are out.
That means: If both slots are used the stock will stop scheduling stuff (eg. planks to construction sites). This can lead to other stocks far away delivering planks to a constructions site that would otherwise be delivered from a stock which is more close.
There is no such limit for settlers that want to go out"
* "only the land ownership at the position of the fight determines whether your motivation counts."
* "the ground resource is saved in the exact same memory address as the index to a potential building or flag on the same position.
Because of this the game distributes the resource to the area around it (if there is enough space for the amount) if you build something. You can destroy resources if you build too many buildings and flags on mountains. 
Freeserf did change this part so you will not have the problem there. But you will loose savegame compatibility"
* 
### original game AI logic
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
*  an error that also exists in the original game where knights may disappear after an battle on open ground

### knight motivation
* Motivation for knight on own territory is always 100% regardless of attack or defend.

Values for motivation
0% = 0
25% = 1024
50% = 2048
75% = 3072
100% = 4096
200% = 8192

attacker: ((1024 << knight_grade) * Motivation) >> 16
defender: ((((1024 << knight_grade) * Motivation) >> 16) * Random(0-65535) >> 16)

if defender_calculation < attacker_calculation
= attacker wins
else
= defender wins 
Even worse: If your motivation is above 100% it only counts if you don't fight on your own territory. So you your knights are weaker on defending your huts than attacking enemy huts.

### environmental sound triggers, limitation, prioritization
"Four channels which collect all sounds for one tick including a priority. So sound with lower prio (which is just the id number of the sound inside the spae-file) will be suppresed by sound with higher prio
eg. two blacksmiths will suppress most of the other sounds
no birds in a loud environment"

    public static void prepareSound(HumanControlValues humanControl, int tempA) {

    if (!SerflingsGame.processSounds) {
        return;
    }

    if (tempA == humanControl.soundPlayingChannels[0]) {
        // Ignore same sound
    } else if (tempA < humanControl.soundPlayingChannels[0]) {
        humanControl.soundPlayingChannels[3] = humanControl.soundPlayingChannels[2];
        humanControl.soundPlayingChannels[2] = humanControl.soundPlayingChannels[1];
        humanControl.soundPlayingChannels[1] = humanControl.soundPlayingChannels[0];
        humanControl.soundPlayingChannels[0] = tempA;

    } else if (tempA == humanControl.soundPlayingChannels[1]) {
        // Ignore same sound
    } else if (tempA < humanControl.soundPlayingChannels[1]) {
        humanControl.soundPlayingChannels[3] = humanControl.soundPlayingChannels[2];
        humanControl.soundPlayingChannels[2] = humanControl.soundPlayingChannels[1];
        humanControl.soundPlayingChannels[1] = tempA;

    } else if (tempA == humanControl.soundPlayingChannels[2]) {
        // Ignore same sound
    } else if (tempA < humanControl.soundPlayingChannels[2]) {
        humanControl.soundPlayingChannels[3] = humanControl.soundPlayingChannels[2];
        humanControl.soundPlayingChannels[2] = tempA;

    } else if (tempA < humanControl.soundPlayingChannels[3]) {
        humanControl.soundPlayingChannels[3] = tempA;
    }
    }

### promotion speeds in different military building types

* Upgrading in castle and stock is the same
* Upgrading in garrison is 1/2 of stock or castle
* Upgrading in watch tower is 1/2 of garrison
* Upgrading in guard room is 1/4 of watch tower
* Upgrading is independent of number of knights
* Upgrading is independent of gold (number, position)
* Every knight calculates it's chance of upgrading by building type only

Q "And the chance for each knight is the same? So a knight of level 1 is upgrading with same chance as a knight of higher level?"

A "No, rate is 1/2 to previous level so it is slower for higher levels"

### poor checking of enemy building closeness when determining readiness flag state

"Btw. new information about the internals of Settlers 1: I created a debug overlay to show all of the positions wich the military buildings do check for enemy territory to define their flag state (from white to thick cross). As you can see in the following screenshot only certain positions are beeing checked which can lead to a white flag even near an enemy building."
![image](https://user-images.githubusercontent.com/45954803/204427215-26ffa59c-2aaa-4a4c-bc28-7e5315c87f2f.png)
![image](https://user-images.githubusercontent.com/45954803/204427201-6db16d67-d1d8-4a6e-926c-4b3fc065399e.png)

"It is the same in the original game. I think this was made on purpose to increase performance by not checking too many positions."

### regarding full-updates vs "skip ticks" for game speed control
"One problem with not doing full updates is send_generic_delay or send_knight_delay from player. Both values are not increased with higher game speed and so requesting is slower on higher speed. I think I found more problems like this so I decided to do full updates which in general is more reliable."

### map size limits (integers)
"I added map size 11 as a preview into Serflings. You may enable preview mode by adding the parameter --enable-preview.
However be warned, the game will not run properly with map sizes bigger than eight. This is mainly because of calculations which rely on fixed byte sizes, which I need to increase on bigger map sizes to allow more settlers and buildings."

Save and load is currently not stable because the the savegame format has fixed byte lengths for all fields which must be raised on maps bigger than 8.
One example: Max number of settlers
nicymike
 — 
Today at 3:22 AM
The max number of settlers for the original game with a map size of 8 is 64 043 (hex: 0xFA2B). For maps bigger than 8 I increased the number to 512 349 (hex: 0x7D15D). While the first number fits into two bytes (0xFFFF) the second number will not. 
Some calculations assume that a number fits into its byte range and will cut it otherwise. This can lead for example to wrong buildings beeing destroyed.
In the beginning the game should work ok (maybe 😉 ) but later if the number of settlers or buildings is bigger than two bytes I would expect weird things to happen. 
nicymike
 — 
Today at 3:32 AM
Btw. dimensions for map sizes are as follows:
```
 1 -   32 x   32
 2 -   64 x   32
 3 -   64 x   64
 4 -  128 x   64
 5 -  128 x  128
 6 -  256 x  128
 7 -  256 x  256
 8 -  512 x  256
 9 -  512 x  512 (not in original game)
10 - 1024 x  512 (not in original game)
11 - 1024 x 1024 (not in original game)
```