Inflectional patterns for nouns should be kept in .csv files in the inflection/nouns directory of this repository.

There are four columns in the `.csv` file for noun inflection.

The first line of a noun stem file should be:

    RuleUrn,InflectionClass,Ending,Gender,Case

Example of a valid row in a noun inflection table:

    nouninfl.h_hs1,<h_hs>,h,fem,nom,sg

Valid values for each column are as follows.

- [rule URN](Noun-inflection-URNs)
- [noun inflection class](Noun-class)
- [ending](Inflection-strings)
- [gender](Gender-values)
- [case](Case-values)
- [number](Number-values)

