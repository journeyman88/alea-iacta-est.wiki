# Base command
Command: `!alea brass-age`

Shortcut: `!alea ba1`

# Description
This command implements the dice rule system of Brass Age and can work in three modes: Initiative mode, Notation mode and Extended mode.
The first one is a simple dice + modifier mode, while the others will calculate successes based on potential, threshold, exploding tens, automatic successes and incremented results.

## Initiative Mode
`!alea ba1 -i <fatigueValue>`

This mode is a simple way to resolve initiative, rolling  1d10 and summing the current fatigue value.

## Notation Mode
`!alea ba1 -n <diceNotation>`

This is a shortcut for the extended mode,translating a single P/T notation (13/6) to -p 13 -t 6. 

## Extended Mode
`!alea ba1 -p <potentialValue> -t <thresholdValue>`

This mode will roll up to 10d10 - depending on the potential - exploding any 10 obtained, then check for success against the threshold and, if the potential is >= 10 adding the relative automatic successes, and doing the dice increment on a dice according to the rules, trying to achieve the maximum number of successes.

## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained in the roll.