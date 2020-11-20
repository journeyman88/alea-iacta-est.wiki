# Base command
Command: `!alea 7th-sea-2nd`

Shortcut: `!alea 7s2`

# Description
This command will roll several d10 and will try to group them together to generate the maximum number of increments, this will work in 2 different modes - Simple Mode and Character Mode - to which can be applied different modifiers.

## Simple Mode
`!alea 7s2 -n <numberOfDice>`

This mode simply roll a certain number of dice and tries to calculate the increments using basic rules (if no modifier is attached).

## Character Mode
`!alea 7s2 -t <traitRank> -s <skillRank>`

`!alea 7s2 -t <traitRank> -s <skillRank> -b <bonusDice>`

This mode, asides from rolling the dice determined by the sum of the parameters, uses the information provided to auto-activate eventual modifiers (reroll one dice, enable double increment, enable dice explosion) according to the rules. (Is also possible that future modifiers will rely on this mode to work, for example a "Joie de vivre" modifier is in the works).
If a modifier is passed, it will compound with those deducted from the parameters.

## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained in the roll.
* `-x` : Will enable the dice explosion on a natural 10.
* `-d` : Will enable the double increment at a 15 or more sum, and calculate the increments accordingly.
* `-r` : Will enable the reroll of a single dice, if there's one or more leftover dice that are not part of any increment, the lowest one will be rerolled and the increments recalculated.
