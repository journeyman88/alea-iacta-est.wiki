# Base command
Command: `!alea lex-arcana-2nd`

Shortcut: `!alea lex`

# Description
This command can take up to 3 parameters, which are the dice points spent on each dice to roll in the single go. In case this is a fate roll, the command will automatically repeat the roll and add the results together.

## Examples
`!alea lex -f <singleDice>`
`!alea lex -f <firstDice> -s <secondDice>`
`!alea lex -f <firstDice> -s <secondDice> -t <thirdDice>`

## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained in the roll, grouped together, to better show eventual fate rolls.