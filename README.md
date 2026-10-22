# Wordle
A simple CLI wordle program

Not fully finished yet, so its not fully functional yet.

_____________________________________________________
In the start, a 5-letter word is chosen as the word you need to guess, that we will refer to as "Random word"

Normally in wordle, when you guess, if a letter is not included in the random word, the letter box gets gray. If the letter is included, but not on the right position, the letter box gets yellow. If the letter is included and on the right position, the letter box gets green. You get 6 guesses.

In my CLI, when you enter a 5-letter word, which we will refer to as "guess word", as a guess, you can get:
- "_": that shows that the letter is not included in the Random word
-  "Y": the letter is "Yellow", it shows that the letter is included, but not on the right position
-   "G": the letter is "Green", it shows that the letter is included and on the right position

If you guess the word in the 6 attempts correctly, you should have "GGGGG" output and win the game.

