Noun stems should be kept in `.csv` files in the `stems/nouns` directory of this repository.

There are seven columns in the `.csv` file for a noun stem.  The first six are mandatory:  the seventh may be empty (but note that for the syntax to parse, there must still be seven columns).

The first line of a noun stem file should be:

    StemUrn,LexicalEntity,Stem,Gender,InflClass,Accent,Tags

Valid values for each column are as follows.

- [stem URN](Noun-stem-URNs)
- [lexical entity URN](Lexical-entity-URNs)
- [stem string](Stem-strings)
- [values for gender](Gender-values)
- [inflectional class](Noun-class)
- [persistent accent](Persistent-accent)

## Other tags
