
User Stories:
***
Card: As a card enthusiast I want a deck with exactly 52 cards for my game to have an accurate game.

Convo: There are four suits with 13 possible face values, making 52 (unique) cards minus jokers. Suits are: hearts, spades, clubs, diamonds. Face values go from Ace (one) to 10, along with jack (11), queen (12), king (13).

Confirm: Check each card in the "array", record value and suit. Confirm that there are 52 unique cards within the bounds.
***
Card: As a mathematician I want a true random shuffle for the deck to guarantee a fair game.

Convo: The Fisher-Yates Shuffle algorithm can be used to fairly shuffle the array with a reasonable efficiency.

Confirm: If the newly shuffled array compared to the old one has even one card in the same spot, re-shuffle until no equality.
***
Card: As a player I want to be able to compare cards by suit and face value so that the game mechanics can work properly.

Convo: We need to compare equality for the suits, and greater than/less than for the face values.

Confirm: If the 3 of clubs shows suit equality with another club and if the 3 of clubs shows less than a card with value 5 but greater than a card with value 2.
***
Card: As a compulsive gambler I want to be able to draw cards for the game so that the game can be played.

Convo: Draw four cards at once popping them off the deck into four different game board arrays.

Confirm: If on draw each game board array has one more card than before draw.
***
Card: As a player I want to be able to remove cards when appropriate so that I can progress in the game.

Convo: We need to have a button for each column to remove the top card if we can. Check if the card up for removal has any other top cards with the same suit and a greater face value.

Confirm: If the Ace of any suit and any other card of that suit are both on the top of their columns, the lesser face valued card can be removed when the button was selected.
***
Card: As a gamer I want to be able to move cards to empty columns so that I can get closer to winning the game.

Convo: We need to check if there is an empty column. And there needs to be a button to allow the player to displace a card from its row. If there is an empty row, we can then move that card to any possible empty row.

Confirm: If the former column of the card has one less card, and there is one less empty column.
***
Card: As a developer, I want the deal button to stop once the deck is empty so that players do not encounter any errors when playing.

Convo: A check if the deck array no longer has any cards in it and disabling the deal button will avoid any problems.

Confirm: If the deck is empty and nothing happens when the deal button is pressed.
***
Card: As a competitive gamer I want to know when the game is won so that I can brag about it and have the knowledge that I did in fact win.

Convo: Checking if each column has exactly one card in it, each being an ace, the game is considered over.

Confirm: If each column only has only an ace, and nothing else, the player is given a victory message.