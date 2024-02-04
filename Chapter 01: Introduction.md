**Chapter 01 of 26**

> This series is work in progress!

So you want to learn stenography! It's a very long road ahead, but I do hope this series will help guide you along the way. Thanks to Plover and the efforts from the Open Steno Project, stenography is no longer only available to aspiring professional court reporters and captioners; though, that route is certainly open and [has been travelled before](https://stanographer.com/)!

# What is Steno?

Stenography (steno for short) is a method of text input that utilizes a chorded keyboard layout to write parts of words, entire words, or even phrases.

That sounds a bit complicated, but bear with me!

Think about how you would type a word such as "complicate" with a regular keyboard. You would simply just press every individual letter on the keyboard:

`c/o/m/p/l/i/c/a/t/e` (slashes represent separators between key presses)

![](img/1-complicate-keyboard.gif)

However, if we wanted to write that with steno, we would simply split the word into larger chunks based on how it sounds:

`com-pli-cate` → `KOPL/PHREU/KAEUT`

Each group of letters in the raw steno above is pressed all at once. You can call the action of pressing down a group of keys a "stroke".

![](img/1-complicate-steno.gif)

### But `KOPL/PHREU/KAEUT` doesn't sound like "complicate" at all!

That is a fair observation, but you have to remember there are only 23 keys on the steno layout. With so few keys to work with, we have to use groups of keys to represent the missing sounds that are not represented by single keys; sometimes these groups of keys appear to be quite arbitrary and must simply be memorized.

> While I say that these groups are arbitrarily assigned, this is not entirely true. There are some really good reasons for these missing sounds are written the way they are on the steno layout. For all intents and purposes, though, these chords need to be memorized arbitrarily.

![](img/1-layout.png)

In our example, `PL` in `KOPL` represents the ending "m" consonant; `HR` in `PHREU` represents the initial "l" consonant; `EU` in `PHREU` represents the "i" vowel, as in "p<ins>i</ins>t"; finally `AEU` in `KAEUT` represents the /eɪ/ diphthong (also called "long a" vowel) as in "f<ins>a</ins>te".

The following table illustrates the sounds that each key group represents in our example.

| | | | | | | | | | | | |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| **Steno Keys** | `K` | `O` | `PL` | | `P` | `HR` | `EU` | | `K` | `AEU` | `T` |
| **Sounds** | c | o | m | | p | l | i | | c | ā | t |

Essentially, `KOPL/PHREU/KAEUT` really just represents `KOM/PLI/KĀT` (where `Ā` represents the "long a" or /eɪ/ diphthong).

And that's basically all there is in principle!

### "Raw steno" terminology

Before we continue, it's important to be aware of some of the terminology surrounding key presses in steno.

* Chord: a group of keys pressed all at once representing a single sound.

* Stroke: a group of keys pressed all at once representing a syllable.

* Outline: a group of one or more strokes that is mapped to a translation.

The terms "stroke" and "chord" are almost synonymous, but there is a subtle distinction between the two. Generally, "stroke" refers to a group of keys that make a complete sound (one that contains at least one vowel and one consonant) and "chord" refers to a group of keys that make a single sound (like one consonant or one vowel).

So, `KOPL/PHREU/KAEUT` would be considered an outline for the word "complicate". It is made up of 3 strokes, one of which is `KOPL`. Within this stroke, there is the `PL` chord that represents the ending "m" consonant.

Don't worry too much about the terminology right now, but it will become important later on.

![](img/1-terminology.png)

Excellent graphic from [Jen's steno explainers](https://steno.sammdot.ca/steno-terminology.png).

### Steno is a primarily phonetic system.

Notice how I have been mentioning sounds rather than the spellings of words. Like, "complicate" is not spelled with a "k" and yet it still uses the `K` key in the first stroke. The reason for this is that English spelling is quite complicated, but its phonetics are comparatively simple. Steno takes advantage of this by being a primarily phonetic system. In general, the way words are written depends on their pronunciation. This is why the `K` key is used in the word "complicate"; "c" in this word has the same sound as "k".

However, if steno were completely phonetic, it would be impossible to differentiate between "gait" and "gate", or "site", "cite", and "sight", or any of the other numerous homophones that English has. Thus, for some words, we do have to take spelling into consideration when writing them with steno. How exactly this is done is dictated by the rules found in a steno theory.

### Steno theory

A steno theory refers to the set of rules that govern how you write words. While the basics (such as everything I've mentioned so far) are more or less the same between theories, there are some subtle differences. If you're starting to learn English steno, it's not too important which theory you start with—it isn't difficult to switch between them.

The primary way steno theories differ is in their philosophy. For example, Phoenix theory is based off of a comprehensive set of rules that you must be fluent with; the benefit is that you will be able to write any word that comes to mind regardless of if you have written it before. On the other side of the spectrum, Magnum theory places more emphasis on learning words themselves through rote memorization. In essence, you learn fewer rules, but you must memorize more words and exceptions.

Most steno theories (like the previously mentioned ones) are not free and require you to purchase textbooks along with their dictionaries. The only free theories (as of this writing) are Lapwing theory, Plover theory, and Platinum theory.

### Dictionaries?

I've been explaining how steno works in principle, but you might also be wondering how the keyboard "knows" how to translate the steno outlines. This translation happens in a steno engine that is either a program on a computer, or in a keyboard's firmware. Steno engines use dictionaries: large files that contain simple 1-to-1 translations between steno outlines and their output. This makes steno entirely deterministic and predictable.

For example, here is one section from Lapwing, a free steno theory and dictionary:

```
"TKUR/KWRABLT": "durability",
"TKUR/KWRES": "duress",
"TKUR/KWRUPL": "durum",
"TKUR/PWHREU": "durably",
"TKUR/AEUGS": "duration",
"TKUR/-BL": "durable",
"TKUR/-BLT": "durability",
"TKURPB": "durn",
"TKURBL": "durable",
```

Although most steno dictionaries tend to have hundreds of thousands of entries, the majority of these are predictable as they follow the rules governed in a steno theory. Stenographers don't simply just memorize every single entry in their dictionary—that would be insane!

You may be wondering what happens when a stenographer comes across a word that is not defined in their dictionary. In these cases, they will fallback on letter-by-letter input (called fingerspelling), or they will add an outline on the fly according to their theory rules. There is no such thing as a "difficult word" to represent in steno strokes. A good theory will provide a set of rules that makes it very easy to break down a complicated word into simple steno strokes.

Another important feature of steno (due in part to its usage of dictionaries) are abbreviated entries, or "briefs". These are outlines that do not 100% follow basic theory rules. They contain fewer strokes and, as a result, are faster to write. This helps for building speed and are often used for the most common words in English.

### Non-word translations

Steno's usage of dictionaries also allows for non-word translations such as symbols, keyboard shortcuts, arrow keys, commands, and so on. It is a myth that steno can only be used to write English text; there are many systems that easily mesh with English steno theories that can allow you to write anything that a regular keyboard can. These systems do not use the phonetics of English steno theories, but rather shapes and chords that are simple and easy to remember. If you've memorized the locations of keys on a QWERTY keyboard (even just a few), you've easily got the mental flexibility to use steno for non-word translations.

Some hobbyists can even use [steno for coding](https://www.youtube.com/watch?v=T_kMd7rxYU0) and [steno with vim](https://www.youtube.com/watch?v=8-oDPhmpN9g)! Of course, that's not to say that everyone should use steno for these purposes, but it is certainly possible and some people prefer it over using a regular keyboard. This series will focus on writing English prose, but in later chapters I will discuss tools that allow you to use steno for editing text, controlling your computer, and even a little coding!

# Conclusion

I hope this has helped to demystify stenography! In the next chapter, I will be discussing steno hardware and software to get you started on learning steno!