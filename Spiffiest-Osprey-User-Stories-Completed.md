Card: As a card enthusiast I want a deck with exactly 52 cards for my game to have an accurate game.

Convo: There are four suits with 13 possible face values, making 52 (unique) cards minus jokers. Suits are: hearts, spades, clubs, diamonds. Face values go from Ace (one) to 10, along with jack (11), queen (12), king (13).

Confirm: Check each card in the "array", record value and suit. Confirm that there are 52 unique cards within the bounds.

Card: As a mathematician I want a true random shuffle for the deck to guarantee a fair game.

Convo: The Fisher-Yates Shuffle algorithm can be used to fairly shuffle the array with a reasonable efficiency.

Confirm: If the newly shuffled array compared to the old one has even one card in the same spot, re-shuffle until no equality.

Card: As a compulsive gambler I want to be able to draw cards for the game so that the game can be played.

Convo: Draw four cards at once popping them off the deck into four different game board arrays.

Confirm: If on draw each game board array has one more card than before draw.

