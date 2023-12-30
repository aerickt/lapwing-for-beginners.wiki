If you have learned Plover theory and are considering switching to Lapwing, have a read through of this page before deciding!

# Plover Theory

Plover theory is a perfectly capable theory. After all, Mirabai Knight, the founder of the Open Steno Project, uses it in her professional work as a stenocaptioner. She has graciously provided her own dictionary (`main.json`) for us hobbyists to use. As with all professional stenographers, she built the majority of this dictionary by herself, having added many of the entries over the years.

However, everyone writes differently. In fact, no two stenographers' dictionaries are ever the same. Many of the entries in `main.json` are simply what made sense to Mirabai at the time. They do not always follow systematic and rigorous rules. Plover theory itself is not very well defined in some areas; to illustrate this, have a look at all the ways to write "monotonous" in `main.json`:

```
"PHO/TPHOT/TPHOUS": "monotonous",
"PHOE/TPHOT/TPHOUS": "monotonous",
"PHOE/TPHOT/TPHUS": "monotonous",
"PHOPB/OT/TPHOUS": "monotonous",
"PHOPB/OT/TPHUS": "monotonous",
"PHOPB/TOPB/TPHUS": "monotonous",
"PHOPB/TPHOT/TPHOUS": "monotonous",
```

There are many different ways to write this word simply because there are no simple rules when it comes to splitting multisyllable words. This would be fine if the dictionary contained every single valid combination, but it doesn't. After all, it is a very time consuming task to add multiple entries for every single word. In the above example, `PHOPB/TPHOT/TPHUS` is missing.

The learning resources such as Learn Plover! and Art of Chording also do not mention any rules about doubling consonants between strokes or about using `OUS` vs `US`. While, I can advise against using `US` from having used `main.json` for a year, it is much harder for me to give a recommendation when it comes to doubling consonants in multisyllable words. It is just poorly defined, and the dictionary does not contain any easy to recognize patterns.

One more issue with `main.json` that is illustrated in the example above is the fact that many write-out entries require briefing techniques. In this case, you must drop the third "o" in "monotonous" since it is unstressed in order to write it out. This is fine for speed, but can be confusing for learners.

The common wisdom to work around these issues (if you would like to stick with Plover theory and `main.json`) is to simply just add entries to fill in these gaps. If you do not want to have to drop unstressed vowels, just add the entry yourself. If you disagree with the dictionary's preference towards `OUS`, it's trivial to add the alternative entries. After all, there is no such thing as a "complete" dictionary and stenographers constantly tweak their own.

However, I disagree with the notion that learners should be doing this right from the start. This is my motivation behind creating Lapwing theory. It is basically "Plover theory but more defined" in that there is always one outline that is correct for a given pronunciation.

I've also gone more into detail about my motivation behind creating Lapwing theory on my [personal website](https://aerick.ca/steno/dictionary-building).

# Lapwing theory

I created the initial Lapwing dictionary in early 2022 and have been refining it since then. So far, it is in a more or less stable state; I only add miscellaneous entries that I come across in my daily computer usage, or remove bad entries that I discover.

## You should not learn Lapwing theory if...

1. ... you are comfortable adding entries to your dictionary.
2. ... you have added well over a few hundred entries already.
3. ... you brief quite heavily and have memorized many of those `main.json`.
	- Lapwing does contain many briefs, but it is still missing quite a few briefs from `main.json`
4. ... you prefer the flexibility of Plover theory and adapting your dictionary to your writing style.
5. ... you dislike the notion of having a single "correct" way to write out a word.
6. ... you are looking for a theory that is not North American centric
   - Sadly, there are currently no freely available steno theories (that I know of) which are based on other variants of English other than general North American

### Using both `main.json` and `lapwing-base.json`

Some recommend using both `main.json` and `lapwing-base.json` in their dictionary stack. This is a great way to slowly teach yourself Lapwing without giving up all your progress on stock Plover. If you've memorized briefs in `main.json` that aren't in Lapwing, this is also a great way to address this issue should you wish to incorporate aspects of Lapwing theory.

However, compound words in `main.json` are quite haphazard, so some users recommend using a derivative of `main.json` with these removed. You can download this dictionary [here](https://cdn.discordapp.com/attachments/1034561356361367683/1189880098082525245/main-without-compounds.json). Just make sure to keep `lapwing-base.json` at a higher priority.

## Differences

To switch to Lapwing theory from Plover theory, you do not necessarily need to work through every single chapter in Lapwing for Beginners. Below is a comprehensive list of all the differences between Plover theory and Lapwing theory as well as the relevant chapters you should read. You can assume anything not listed to be equivalent to Plover theory.

If you would still like to switch to Lapwing theory, I recommend reading through this entire section before finally deciding if trying it out is for you.

### Top S number key

Lapwing theory uses the number key quite extensively for proper nouns (and sometimes as another disambiguator). The number bar on professional machines is in an inconvenient location. Furthermore, the finger you use differs depending on the other keys in the stroke. It is also not possible to include the number key in every single chord.

Thumb number keys (thumber keys) aren't much better either. It is impossible to write `#AOEU`, for example. Instead, Lapwing theory relocates the number key to the top S key on the left.

![](img/2-key-positions.png)

Please see [chapter 5](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-05:-Lapwing-Dictionary,-Left-Hand-Basics,-Missing-Vowel#relocate-the-number-key) to configure Plover to use this key.

### `KWR*` for y

Use `KWR*` for the initial "y" consonant.

Please see [chapter 6](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-06:-Left-Hand-Consonants-Continued#left-hand-g-n-and-y) for practice.

#### Examples
- yes `KWR*ES`
- yurt `KWR*URT`

### `TP*` for ph

Use `TP*` for the initial "ph" consonant.

#### Examples
- phone `TPO*EPB`

### Usage of `AU`

The `AU` vowel has the same sound as `O` as in "bot", but is used in words that are not spelled with a single o.

Please see [chapter 8](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-08:-Vowels-Continued#au) for practice.

#### Examples
- bought `PWAUT`
- watt `WAUT`

### `*PL` for mp

Unlike Plover theory, Lapwing exclusively uses `*PL` for the ending mp sound.

#### Examples
- bump `PW*UPL`
- lamp `HRA*PL`

### `-PLT` for ment

Use `-PLT` as a compound cluster for ment.

#### Examples
- garment `TKPWARPLT`
- torment `TORPLT`

### `-LT` for let

Use `-LT` as a compound cluster for let.

#### Examples
- starlet `STARLT`
- roulette `RAOULT`

### Miscellaneous theory for basic words

Make sure to read [chapter 12](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-12:-Wrapping-Up-Basic-Words).

### Prefixes and suffixes

Lapwing theory prioritizes prefix and suffix strokes for the most "obvious" outlines. For example, `OUT` is given to the `{out^}` prefix so you must use `O*UT` or `AOUT` to write the word "out".

Suffixes usually use `KWR` as a linker chord. This chord signifies that the stroke should attach to the previous word. For example, to write the word "flotation", you would write `TPHROET/KWRAEUGS`.

You should also only use prefixes and suffixes when it semantically makes sense. For example, you would not write the "er" in the word "coriander" using the `{^er}` suffix since "coriand" is not a root word that the suffix is modifying.

Make sure to read [chapter 13](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-13:-Prefixes-and-Suffixes) and [chapter 14](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-14:-Suffix-Keys-and-Compound-Words) for more detail on how prefixes and suffixes work.

### Compound words

Compound words are written by including the asterisk in the first stroke of the second word.

#### Examples
- eyelash `AOEU/HRA*RB`
- grasshopper `TKPWRAS/HO*P/*ER`

### Syllabic splitting

Lapwing theory uses a strict method of splitting syllables. In short, every single stroke should start with a consonant (or `KWR`) and should not double the same consonant sound across two strokes.

This is one of Lapwing's key differences, so be sure to read [chapter 15](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-15:-Syllabic-Splitting).

#### Examples
- bunion `PWUPB/KWROPB`
- monotonous `PHO/TPHO/TO/TPHUS`
- shatter `SHA/TER`
- violet `SRAOEU/KWROLT`

### Right hand numberpad

Numbers are written one digit at a time using a right hand numberpad and the number key. Please see [chapter 17](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-17:-Fingerspelling-and-Numbers) for more details.

### Proper nouns

Proper nouns are written by including the number key in the first stroke of the proper noun.

#### Examples
- Bob `#PWOB`
- Cameron `#KA/PHER/KWROPB`

### Miscellaneous theory principles

Be sure to read [chapter 21](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-21:-Theory-Principles-Wrap-up) and [chapter 22](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-22:-End-of-Basic-Theory).