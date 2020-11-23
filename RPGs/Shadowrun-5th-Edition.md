# Base command
Command: `!alea shadowrun-5th`

Shortcut: `!alea sr5`

# Description
This command will roll a pool of several d6, then according to the 5th edition rule will evaluate Hits, Miss (of which will count the ones), and also will communicate eventual Glitches and Critical Glitches. If a limit is provided it will also limit the success number to that (outside of modifiers).

## Example
`!alea sr5 -n <numberOfDice>`
`!alea sr5 -n <numberOfDice> -l <limitValue>`
`!alea sr5 -s`

## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained in the roll.
* `-p` : Will enable a the 'Push the Limit' mode, enabling the Rule of Six and ignoring an eventual limit.
* `-s` : Will enable a the 'Second Chance' mode, rerolling all dice in the previous roll that generated a Miss. Requires that the last roll of the user was of this system and that was done in the last 2 minutes.