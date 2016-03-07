# Overview

We need to maintain HMT files for two kinds of data: **morphological stems**, and for **inflectional patterns**.  Both kinds of data can be maintained in `.csv` files.

The Kanōnes parsing system supports multiple orthographic systems for encoding Greek.  The HMT project is using the  conventional orthography of printed literary Greek, encoded in an ASCII-only representation, [documented here](http://neelsmith.github.io/greeklang/basics/specs/orthography/AsciiXlit.html).





## Morphological Stems

Morphological stems are organized in categories roughly corresponding to traditional designation of part of speech.  More precisely, each category is defined by a unique set of properties (the columns in a `.csv` file).  "Adjectives", for example, must include an indication of what syllable the accent persists on, while verb stems do not.  In addition to persistent accent, "Nouns" must include a gender.


- How to edit `.csv` files for [noun stems](Noun-stems)

## Inflectional patterns

:  more precisely, they are organized by the form of analysis that applies to the stem.  We will begin by working on "noun" patterns:  more precisely, stems that are analyzed by the pattern `gender-case-number`.  (Note that this pattern differs from "adjectives", which are analyzed by the pattern `gender-case-number-degree`.)



