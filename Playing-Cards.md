The Playing Cards game allows you to access a deck of cards and poker chips to play a variety of card-based games.

![Playing Cards Menu](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/games-cards-play.png)
![Playing Cards Menu](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/games-cards.png)

### Image Targets

The following list of image targets are needed for the playing cards game:

| Image Targets      | Item |
| ----------- | ----------- |
| Tarmac      | Deck       |
| Stones   | Chip case        |
| Vortex   | Hand toolbar        |

### Hand toolbar

The primary means for interacting with the virtual objects is through the hand toolbar.

![Hand Toolbar](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/hand-toolbar.png)

The hand toolbar allows for the selection and manipulation of a variety of game pieces.

### Deck

Upon load, the deck contains a shuffled stack of 52 face-down cards.

![Deck](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/deck.png)

If touched with the hand toolbar, the deck supports the following manipulation modes:

| Mode      | Description |
| ----------- | ----------- |
| Move      | Move the deck to a new position using the hand toolbar.       |
| Rotate   | Rotate the deck to a new orientation using the hand toolbar.        |
| Shuffle   | Shuffle the current cards in the deck.        |
| Deal   | Deal the top card.        |
| Collect   | Collect all dealt cards.        |

### Cards

Once dealt from the deck, a card becomes an interactable virtual object.

![Hand Toolbar](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/card.png)

If touched with the hand toolbar, a card supports the following manipulation modes:

| Mode      | Description |
| ----------- | ----------- |
| Move      | Move the card to a new position using the hand toolbar.       |
| Rotate   | Rotate the card to a new orientation using the hand toolbar.        |
| Discard   | Return the card to the deck.        |
| Flip   | Flip the card.       |

### Chip Case

The chip case is used to manage all chips within the Playing Cards game.

![Chip Case](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/chip-case.png)

If touched with the hand toolbar, the chip case supports the following manipulation modes:

| Mode      | Description |
| ----------- | ----------- |
| Deal      | A menu opens to specify the number of chips to deal.       |
| Collect   | Collects all delt chips.      |

The chip case can be moved and rotated by physically moving its image target.

### Chips

Once dealt from the chip case, a chip becomes an interactable virtual object.

![Chip](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/chip.png)

If touched with the hand toolbar, a chip supports the following manipulation modes:

| Mode      | Description |
| ----------- | ----------- |
| Move      | Move the chip to a new position using the hand toolbar.       |
| Discard   | Return the chip to the chip case.        |

### Wayfinding

To orient oneself in the game environment, indicators have been set up. There exist two dummy bots that move around the outside of the game area. This is to mimic functionality as if there were other players. These bots are highlighted both on a minimap and with off-screen indicators.

![Minimap](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/minimap.png)

![Bot](https://github.com/samsilverman/Mobile-GamAR/blob/master/Misc/Images/bot.png)
