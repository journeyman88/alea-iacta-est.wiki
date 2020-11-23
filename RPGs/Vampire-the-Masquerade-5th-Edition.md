# Base command
Command: `!alea vampire-5th`

Shortcut: `!alea vt5`

# Description
This command will roll several d10 and will check for successes, this will also check for critical successes. If a hunger value is passed it will consider this for the roll (ex. if 8 dice are requested and a hunger value of 3 is passed it will roll 5 normal dice and 3 hunger dice), and eventual chance for Messy Criticals, or Bestial Failures will be communicated.

## Examples
`!alea vt5 -n <numberOfDice>`
`!alea vt5 -n <numberOfDice> -u <hungerValue>`
`!alea vt5 -r`

## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained in the roll.
* `-r` : Will do a reroll - based on the last result obtained by the user - according to the 'Willpower' rule. Requires that the last roll of the user was of this system and that was done in the last 2 minutes.