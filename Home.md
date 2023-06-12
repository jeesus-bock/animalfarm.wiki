# Random ramblings and ideas etc.

## Gameplay
The gameplay ought to be defined better at some point. Right now we have a moving player, but no interactions with animals.

### Animals
Animals could be classified as:
- Prey, animals that get eaten.
- Predator, animals that just look for food.
- Friend, conscious species that don't attack and maybe assist the player.
- Enemy, conscious species that actively attack player if they see fit.
- NPCs? Shopkeeper type of characters, or maybe even ones with dialogue.
These could map straight to the AI used.

#### Species
At the moment the available species are pretty random. There's no theme or anything as it's still on the drawing board.

### Time
Right now the systems run on both server tick event and on player movement. This gives the animals extra turns and I'm thinking of scrapping the real-time mode at least wrt. the ECS runSystems. That would leave the game with turn-based action. I'm still thinking the real-time could be used for something, for example weather effects.