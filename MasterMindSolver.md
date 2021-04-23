# What is Master Mind?

Master Mind is a code-breaking game where a secret code is set and you attempt to figure out what it is.
The board game version is typically six different colors of peg which make up the code, and four code positions.
The solver makes a guess at the code, and is told how many items have the right color in the right position, and how many items are the right color, but in the wrong position.
This is most often represented with fully right guesses being colored pegs, and right color but wrong position being white pegs.
The solver then uses this information and any information from previous answers to make another guess.

A more thorough write up can be found on [wikipedia](https://en.wikipedia.org/wiki/Mastermind_(board_game))

## So... this solves Master Mind puzzles?

Yup. It shows up multiple times in at least one game I know of, and I don't doubt it exists in others. And since I was writing one I figured I'd include it in the MDK.

Stepping through, basically:

* You make a new solver, telling it what the options are and how many places are in the code, whether you can use the same option twice, etc.
* You get a guess using :getValidGuess()
* After playing your guess, you tell the solver what the result was. If you do not use the last suggestion from the solver, check the [[MasterMindSolver: Examples]] page for how to include the guess you used.
* The solver will go through and remove any remaining possible answer which would not give the same result for your guess if it were the correct answer
* You ask for a valid guess using :getValidGuess()
* After playing your guess, you tell the solver.... etc

## Acknowledgements

I got the math/algorithm for turning a guess number into an actual guess from [SFTM v2.0](http://www.inshame.com/2009/10/sftm-v20.html)

## Additional Documentation

[[MasterMindSolver: Examples]] \
[API Docs](https://demonnic.github.io/mdk/current/classes/MasterMindSolver.html)

## Stats for nerds

[[MasterMindSolver: Benchmarks]]
