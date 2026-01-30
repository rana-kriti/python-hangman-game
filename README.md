# python-hangman-game

This is a simple command-line Hangman game written in Python.
The program randomly selects a word, and the player has a limited number of chances to guess the word one letter at a time.

## How the Game Works
- A random word is chosen from a predefined list.
- The word is hidden using dashes (-) representing each letter.
- The player has 7 chances to guess the correct letters.
- For each correct guess, the letter is revealed in the word.
- For each incorrect guess, the remaining chances decrease.
- The game ends when:
  - The player guesses the full word correctly (Win), or
  - All chances are exhausted (Lose).
 
## Game Rules
- Only one letter should be entered at a time.
- Input is automatically converted to uppercase.
- Repeated incorrect guesses reduce chances.
- The correct word is revealed at the end of the game.
