# Base command
Command: `!alea not-the-end`

Shortcut: `!alea nte`

# Description
This command will simulate a bag of tokens built according to the Not The End manual - a number of white tokens equals to the traits used, a number of black tokens equals to the difficulty rating - and extract up to 4 tokens to get the results.

## Examples
`!alea nte -t <numberOfTraits> -d <difficultyRating> -e <tokensToExtract>`
`!alea nte -r`

## Roll modifiers
Passing these parameters, the associated modifier will be enabled:

* `-v` : Will enable a more verbose mode that will show a detailed version of every result obtained, and the composition of the bag after the extraction.
* `-r` : Will activate the 'Take a Risk' mechanic, taking the previous result and extracting tokens from the same bag to reach a total of 5 tokens extracted. Requires that the user has done an extraction in the last 2 minutes.
