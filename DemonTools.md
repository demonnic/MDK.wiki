## What is this thing?

This is a place for items which don't really fit in anywhere or I don't feel like there's enough to make its own module. \
That being said there are definitely a few categories things call into.

## Color related things

These could almost be their own module at this point, but I'm loathe to pull them out. There are functions for converting the formats for cecho, decho, etc from one to another.
For example, [ansi2cecho](https://demonnic.github.io/mdk/current/modules/demontools.html#ansi2cecho) takes ansi text and formats it for cecho.
Along the same lines there are:

* [cecho2decho](https://demonnic.github.io/mdk/current/modules/demontools.html#cecho2decho)
* [hecho2html](https://demonnic.github.io/mdk/current/modules/demontools.html#hecho2html)
* etc
* [append2decho](https://demonnic.github.io/mdk/current/modules/demontools.html#append2decho)
  * takes whatever you have copy()ed and returns it as decho.
* [displayColors](https://demonnic.github.io/mdk/current/modules/demontools.html#displayColors)
  * like showColors but in my opinion better
* [string2color](https://demonnic.github.io/mdk/current/modules/demontools.html#string2color)
  * takes a string and generates a color based on it. Will return the same color every time for the same string.
* and many more.

## File functions

* [exists](https://demonnic.github.io/mdk/current/modules/demontools.html#exists)
  * returns true if file or directory exists
* [isDir](https://demonnic.github.io/mdk/current/modules/demontools.html#isDir)
* [mkdir_p](https://demonnic.github.io/mdk/current/modules/demontools.html#mkdir_p)

## Misc crap

* [milliToHuman](https://demonnic.github.io/mdk/current/modules/demontools.html#milliToHuman)
* [isWindows](https://demonnic.github.io/mdk/current/modules/demontools.html#isWindows)
  * Are you running on windows OS? Pretty much what it says on the tin.
* [scientific_round](https://demonnic.github.io/mdk/current/modules/demontools.html#scientific_round)
  * nerd
* and more

## Examples

The [API Docs](https://demonnic.github.io/mdk/current/modules/demontools.html) contain examples for most of the individual functions, and a complete list of what is available.
