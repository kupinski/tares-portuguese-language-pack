# Notices

## wordfreq-derived rank data

This product includes five-letter English, Spanish, Portuguese, French, and
German word-rank data derived from `wordfreq` by Robyn Speer and contributors.

- Project: https://github.com/rspeer/wordfreq
- Version used to generate language-pack rank files: 3.1.1
- wordfreq code license: Apache-2.0
- wordfreq data license: Creative Commons Attribution-ShareAlike 4.0
  International and source-specific attribution requirements documented by the
  wordfreq project
- Derived Tares data files:
  - `LanguagePacks/en/wordRanks.json`
  - `LanguagePacks/es/wordRanks.json`
  - `LanguagePacks/pt/wordRanks.json`
  - `LanguagePacks/fr/wordRanks.json`
  - `LanguagePacks/de/wordRanks.json`
- Derived Tares data license: Creative Commons Attribution-ShareAlike 4.0
  International, https://creativecommons.org/licenses/by-sa/4.0/

Tares transforms wordfreq output by filtering to the five-letter lowercase words
bundled in each language pack, excluding entries with zero Zipf frequency,
normalizing the remaining Zipf frequencies to a 0-100 score within that word
list, and rounding scores to four decimal places.

wordfreq documents source data derived from, or informed by, Google Books Ngrams,
Google Books Syntactic Ngrams, the Leeds Internet Corpus, Wikipedia, ParaCrawl,
OPUS OpenSubtitles, SUBTLEX word lists, and statistics collected from Twitter in
accordance with Twitter's developer terms. See the wordfreq repository for the
full source list and citations.

For research citation, wordfreq requests:

Robyn Speer. (2022). rspeer/wordfreq: v3.0. Zenodo.
https://doi.org/10.5281/zenodo.7199437

## Spanish word list

The Spanish `LanguagePacks/es/words.txt` is generated from the `es_5words.txt`
seed list in `Hugo0/wordle` and the Spanish Hunspell dictionary from
`wooorm/dictionaries`. Tares expands lowercase Hunspell stems with prefix and
suffix rules, filters to five-letter alphabetic words, and merges those words
with the Hugo0 seed list.

- Seed project: https://github.com/Hugo0/wordle
- Seed source file: https://github.com/Hugo0/wordle/blob/main/webapp/data/languages/es/es_5words.txt
- Hunspell project: https://github.com/wooorm/dictionaries/tree/main/dictionaries/es
- Hunspell source files:
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/es/index.aff
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/es/index.dic
- Hunspell dictionary license chosen for Tares: MPL-1.1
- Upstream Hunspell dictionary license options: GPL-3.0 OR LGPL-3.0 OR MPL-1.1
- Generated Tares files:
  - `LanguagePacks/es/pack.json`
  - `LanguagePacks/es/words.txt`
  - `LanguagePacks/es/topWords.json`
  - `LanguagePacks/es/wordRanks.json`
- Language-pack source notice: `LanguagePacks/es/README.md`
- MPL-1.1 license text: `LanguagePacks/es/LICENSE-MPL-1.1.txt`

Tares distributes the Spanish Hunspell-derived language-pack data under the
MPL-1.1 option. The generated Spanish language-pack files above, this notice,
the original Hunspell source-file links, and a copy of the MPL-1.1 license text
should be included in the public data/source repository for this app.

The `Hugo0/wordle` repository notes that language data has individual copyright;
its README identifies `wooorm/dictionaries` as the source for most non-English
word lists. Tares uses Hugo0's Spanish list as a seed and expands the Spanish
pack from the wooorm Spanish Hunspell dictionary under MPL-1.1.

## Brazilian Portuguese word list

The Brazilian Portuguese `LanguagePacks/pt/words.txt` is generated from the
`pt_5words.txt` seed list in `Hugo0/wordle` and the Portuguese Hunspell
dictionary from `wooorm/dictionaries`. Tares expands lowercase Hunspell stems
with prefix and suffix rules, filters to five-letter alphabetic words, filters
to the configured Brazilian Portuguese language-pack letters, and merges those
words with the Hugo0 seed list.

- Seed project: https://github.com/Hugo0/wordle
- Seed source file: https://github.com/Hugo0/wordle/blob/main/webapp/data/languages/pt/pt_5words.txt
- Hunspell project: https://github.com/wooorm/dictionaries/tree/main/dictionaries/pt
- Hunspell source files:
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/pt/index.aff
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/pt/index.dic
- Hunspell dictionary license chosen for Tares: MPL-2.0
- Upstream Hunspell dictionary license options: LGPL-3.0 OR MPL-2.0
- Generated Tares files:
  - `LanguagePacks/pt/pack.json`
  - `LanguagePacks/pt/words.txt`
  - `LanguagePacks/pt/topWords.json`
  - `LanguagePacks/pt/wordRanks.json`
- Language-pack source notice: `LanguagePacks/pt/README.md`
- MPL-2.0 license text: `LanguagePacks/pt/LICENSE-MPL-2.0.txt`

Tares distributes the Portuguese Hunspell-derived language-pack data under the
MPL-2.0 option. The generated Portuguese language-pack files above, this
notice, the original Hunspell source-file links, and a copy of the MPL-2.0
license text should be included in the public data/source repository for this
app.

The `Hugo0/wordle` repository notes that language data has individual
copyright; its README identifies `wooorm/dictionaries` as the source for most
non-English word lists. Tares uses Hugo0's Portuguese list as a seed and
expands the Portuguese pack from the wooorm Portuguese Hunspell dictionary
under MPL-2.0.

## French word list

The French `LanguagePacks/fr/words.txt` is generated from the `fr_5words.txt`
seed list in `Hugo0/wordle` and the French Hunspell dictionary from
`wooorm/dictionaries`, which is generated from Grammalecte. Tares expands
lowercase Hunspell stems with prefix and suffix rules, filters to five-letter
alphabetic words, filters to the configured French language-pack letters, and
merges those words with the Hugo0 seed list.

- Seed project: https://github.com/Hugo0/wordle
- Seed source file: https://github.com/Hugo0/wordle/blob/main/webapp/data/languages/fr/fr_5words.txt
- Hunspell project: https://github.com/wooorm/dictionaries/tree/main/dictionaries/fr
- Original dictionary project: https://grammalecte.net/
- Hunspell source files:
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/fr/index.aff
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/fr/index.dic
- Hunspell dictionary license chosen for Tares: MPL-2.0
- Upstream Hunspell dictionary license: MPL-2.0
- Generated Tares files:
  - `LanguagePacks/fr/pack.json`
  - `LanguagePacks/fr/words.txt`
  - `LanguagePacks/fr/topWords.json`
  - `LanguagePacks/fr/wordRanks.json`
- Language-pack source notice: `LanguagePacks/fr/README.md`
- MPL-2.0 license text: `LanguagePacks/fr/LICENSE-MPL-2.0.txt`

Tares distributes the French Hunspell-derived language-pack data under MPL-2.0.
The generated French language-pack files above, this notice, the original
Hunspell source-file links, and a copy of the MPL-2.0 license text should be
included in the public data/source repository for this app.

The `Hugo0/wordle` repository notes that language data has individual
copyright; its README identifies `wooorm/dictionaries` as the source for most
non-English word lists. Tares uses Hugo0's French list as a seed and expands
the French pack from the wooorm French Hunspell dictionary under MPL-2.0.

## German word list

The German `LanguagePacks/de/words.txt` is generated directly from the German
word list exposed by `wordfreq`. Tares filters that list to five-letter
lowercase words, keeps words at or above Zipf frequency 2.0, and filters to the
configured German language-pack letters.

- Source project: https://github.com/rspeer/wordfreq
- Source language: German, `de`
- Source threshold: Zipf frequency 2.0 or higher
- Source license: Creative Commons Attribution-ShareAlike 4.0 International
  and source-specific attribution requirements documented by `wordfreq`
- Generated Tares files:
  - `LanguagePacks/de/pack.json`
  - `LanguagePacks/de/words.txt`
  - `LanguagePacks/de/topWords.json`
  - `LanguagePacks/de/wordRanks.json`
- Language-pack source notice: `LanguagePacks/de/README.md`
- CC BY-SA 4.0 license text: `LanguagePacks/de/LICENSE-CC-BY-SA-4.0.txt`

Tares does not use the German Hunspell dictionary from `wooorm/dictionaries`,
because that dictionary is licensed under GPL-2.0 OR GPL-3.0. The generated
German language-pack files above, this notice, and a copy of the CC BY-SA 4.0
license text should be included in the public data/source repository for this
app.
