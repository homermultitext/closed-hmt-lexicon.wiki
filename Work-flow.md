Typical work flow for editors:


In the `hmt-lexicon` repository:

1. Add vocabulary entries (morphological stems) to a new, local `.csv` file.
2. Run `sh loadData.sh` to load data into the parsing system.


In the `greeklang/morphology` repository:

1. Build new parser:  `gradle clean && gradle buildStems && gradle fst`
2. Test new fst:  `fst-mor build/greek/greek.a`

If you're happy with the results:

1. copy/paste new entries into a `hmt`-prefixed file  in the github repo (using a web browser)
2. delete local copy
3. `git pull` in hmt-lexicon