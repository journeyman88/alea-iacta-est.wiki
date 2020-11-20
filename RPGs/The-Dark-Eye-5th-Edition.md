# Base command
Command: `!alea the-dark-eye-5th`

Shortcut: `!alea da5`

# Description
This command implements the dice rule system of The Dark Eye and can work in two modes: Attribute mode and Skill mode.

## Attribute Mode
`!alea da5 -a <attributeValue>`

This mode will roll 1d20 and check it against the attribute, it will also auto-roll confirmation in case of possible critical success or critical failure. 

## Skill Mode
`!alea da5 -sp <skillPoints> -s1 <firstAttribute> -s2 <secondAttribute> -s3 <thirdAttribute>`

This mode will attempt a skill check, rolling 1d20 for each attribute, automatically checking for Success, spending skill points to transform Failures into successes, checking for Critical Success ( 1, 1, n ), Spectacular Success ( 1, 1, 1 ) or the respective failures; then communicate the result and the achieved QL for the check. 


## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained in the roll.