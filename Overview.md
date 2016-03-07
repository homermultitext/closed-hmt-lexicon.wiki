# Overview

We need to maintain HMT files for two kinds of data: **morphological stems**, and for **inflectional patterns**.  Both kinds of data can be maintained in `.csv` files.

The Kanōnes parsing system supports multiple orthographic systems for encoding Greek.  The HMT project is using the  conventional orthography of printed literary Greek, encoded in an ASCII-only representation, [documented here](http://neelsmith.github.io/greeklang/basics/specs/orthography/AsciiXlit.html).





## Morphological Stems

Morphological stems are organized in categories roughly corresponding to traditional designation of part of speech.  More precisely, each category is defined by a unique set of properties (the columns in a `.csv` file).  "Adjectives", for example, must include an indication of what syllable the accent persists on, while verb stems do not, while "Nouns", in addition to persistent accent,  must include a gender.

How to edit `.csv` files for:

-  [noun stems](Noun-stems)
- adjective stems
- verb stems
- indeclinable forms

## Inflectional patterns

The format of`.csv` files for infectional patterns is determined by the form of analysis that applies to that ending.  Inflectional patterns for "noun" are analyzed by the pattern `gender-case-number`, for example, while "adjectives" are analyzed by the pattern `gender-case-number-degree`.


How to edit `.csv` files for:

- noun inflection
- adjective inflection
- adverb inflection
- indeclinable forms
- verbal inflection:
    - conjugated verb forms
    - infinitive verb forms
    - participial verb forms
    - verbal adjective forms
- 