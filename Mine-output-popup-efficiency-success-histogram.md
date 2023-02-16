In the original game a mine's output is shown as a percentage, starting at zero, increasing as the mine operates to around 100% if the mine is placed on an ample resource, and then it will eventually begin to decline to zero.  Once it reaches near-zero the game will trigger a "this mine hauls no more resources" popup notification.  

The game internally stores the last 16 results (success or failure to find a resource) and shows the percentage of successes as the efficiency, which explains why it starts at zero, then goes up a bit by "1/16th of 100%" instead of going straight to 50% or 100% if a resource find on first try.  

This is all a bit confusing, so instead I have changed the popup to draw the actual results as a series of success (green) /  failure (red) bars for the last 16 attempts, and the player should demolish the mine once it is mostly or entirely red.

Internally, this code is also re-using the threat_level integer variable to store information about how many attempts have been made, to distinguish new mines from established ones.  The threat_level variable is normally only used for military buildings, and is persisted to save games, so it seemed like a good fit rather than adding a new variable and adding it to save game format.  

![forkserf_mining_output_indicator](https://user-images.githubusercontent.com/45954803/219265851-aa37d6ee-aba4-49dc-82a3-4d37d41e848f.png)


The underlying behavior of this is (pasting from code comment):
`// explanation of mining progress indicator:`
`//  I believe that the 'progress' integer is used as an array of bits`
`//  and the bits represent whether or not a resource was found during`
`//  the last miner activity.  When the mine becomes active, the bit-array`
`//  is shifted left, dropping the oldest result.  If a resource is found, `
`//  the least significant bit is set to 1 by the if (res){progress++} code`
`//  if a resource is not found, the bit is left at 0.  `
`//  These 1s or 0s represent the last XX results`
`//  and are also used to calculate the mine percentage efficiency`
`//  progress of 0x8000/32768 is represented in binary as 1000000000000000`
`//  which means a long string of failed efforts, meaning the resource`
`//  sought is likely depleted`
`//  new mines start at progress 0, which is 0000000000000000`
`//  they cannot be marked as depleted until they reach 1000000000000000`
`//  which means they have been active at least 16 times`
`//`
`//  to detect depletion EARLIER, could test to see if the leftmost digits`
`//  contain any 1s (to show the mine is not brand new) and also if the `
`//  rightmost digits contain a string of zeros`
`//`