# Sol Cesto (Manual AP Randomizer)

This manual archipelago randomizer implementation is made by me.

(Manual for Archipelago is an "honor system" randomizer where the player uses the client to "manually" keep track of their items and click buttons to send their locations as part of a multiworld randomizer.)

## Support

I plan on maintaining this manual, I have a lot of free time, so if there is any issue with it, tell me and I'll be able to fix it quickly. The randomizer is currently in need of further testing.

There is no customizable options, as I'm still trying to figure out how it works. Feel free to lend a hand if you wish.

## Important Information

- The special room locations require you to interact with the room. It's especially notable for the shop and beggar, as those are the only ones that can be skipped.
- The number of coins in the well locations determines the number of coins you need to put in the well at once.
- Achieving a victory with a character will always send a gem.
- The manual expects you to have a 100% save file (or almost), as you need access to all the characters, special rooms and other game mechanics, but do not need all upgrades in the constellations.
- Your starting character is chosen at random, you will receive an item at the start to indicate who it is.

## How to Play

1. Go to the [latest release on the Releases page](https://github.com/ZozoRatQueen/SolCestoManualAP/releases).
2. Under Assets, click the `.apworld` and `.yaml` files to download them.
3. Put the `.apworld` in your Archipelago install's `custom_worlds` folder.
4. Put the `.yaml` in your Archipelago install's `Players` folder, and change the player name in the YAML.
5. Generate your multiworld and start the multiworld as you would with any other Archipelago game.
6. Use the Manual client as described in the Manual for Archipelago documentation.

## Game Details

**Game:** Sol Cesto

**Checks:** Biome Clears (Per Character), Source, Stone Statue, Metal Statue, Blacksmith, Beggar, Well and Shop Buys.

**Items:** Characters, Consumables (Strawberry Juice, Bubble, Sun Potion, etc.), Biomes, Flute, Songs Golden Bug and Gems.

**Victory Conditon:** Win with 4 characters. (4 gems)

