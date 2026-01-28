#wordle game 

This is a text based python version of the online puzzle game Wordle

For the hint logic I followed a two pass approach to get the duplicates correct.
1. first pass - For this I wanted to build something that identified all the letter in the exact correct positions. I did this by counting each letter in a corectlyPlaced counter. I then decremented their count in the 'remainingCounts' so they can't be reused.
2. second pass - For the positions that aren't correctly placed are checked to see if they still exist, if it does then it get marked in incorrectlyPlaced showing that it is in the word just not in the right place. If its not then it goes in notInpuzzle. 

Challenges:
- **Duplicate letter handling: Initially, I marked misplaced letters without considering whether a duplicate had already been matched in the correct position.
- **Output formatting: I had to match the exact multi-line format from the examples so the game loop would display hints correctly. I solved this by implementing `__repr__` in the `Hint` class.

