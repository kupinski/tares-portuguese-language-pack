# Tares Brazilian Portuguese Language Pack Source Notice

This folder contains generated Brazilian Portuguese language-pack data for Tares.

## Files

- `words.txt`: Five-letter Portuguese words generated from the sources below.
- `pack.json`: Portuguese language-pack metadata, including the keyboard layout,
  word length, supported script, and commonness fallback data.
- `wordRanks.json`: Portuguese Practical-mode commonness scores derived from
  `wordfreq`.
- `topWords.json`: Suggested starting words generated from the Portuguese word
  list and rank data.
- `LICENSE-MPL-2.0.txt`: Mozilla Public License 2.0 license text.

## Word-List Sources

- Seed list: Hugo0/wordle Portuguese `pt_5words.txt`
  - https://github.com/Hugo0/wordle/blob/main/webapp/data/languages/pt/pt_5words.txt
- Hunspell dictionary: wooorm/dictionaries Portuguese dictionary
  - https://github.com/wooorm/dictionaries/tree/main/dictionaries/pt
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/pt/index.aff
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/pt/index.dic

The Portuguese Hunspell dictionary is dual-licensed upstream as
`LGPL-3.0 OR MPL-2.0`. Tares uses the MPL-2.0 option for the Portuguese
Hunspell-derived language-pack data.

## Frequency Source

`wordRanks.json` includes commonness scores derived from `wordfreq` 3.1.1:

- https://github.com/rspeer/wordfreq
- wordfreq code license: Apache-2.0
- wordfreq data license: Creative Commons Attribution-ShareAlike 4.0
  International and source-specific attribution requirements documented by the
  wordfreq project

## Tares Transformations

Generated on 2026-05-27 for Tares.

Tares expands lowercase Portuguese Hunspell stems with prefix and suffix rules,
filters to five-letter alphabetic words, filters to the configured Brazilian
Portuguese language-pack letters, and merges those words with the Hugo0
Portuguese seed list. Tares then filters wordfreq output to the Portuguese
language-pack words, excludes zero-frequency entries, normalizes remaining
Zipf frequencies to a 0-100 score within the pack, and rounds scores to four
decimal places.

Generated output counts:

- `words.txt`: 22,086 words
- `wordRanks.json`: 8,716 ranked words
- `topWords.json`: 100 suggested opening words

## Distribution Note

When Tares distributes an app build containing this Portuguese language pack,
the generated files in this folder should remain publicly available under the
licenses and notices described here. The commercial Tares app code is a larger
work and is licensed separately from this language-pack data.
