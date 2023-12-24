**Chapter 05 of 26**

# Recommended pace

**Recommended time to spend on this chapter: 2–5 days.**

1. Set up [`lapwing-base.json`](#lapwing-dictionary) (**5 minutes**)
2. Familiarize yourself with [Typey Type](#typey-type) (**5 minutes**)
   * Play around with various settings if you'd like
3. Read [Basic phonetics—single syllable words](#basic-phoneticssingle-syllable-words) and complete the drill (**20 minutes**)
   * Repeat the drill as needed.
4. Read [The missing short vowel](#the-missing-short-vowel) and complete the drill (**15 minutes**)
   * Repeat the drill as needed
5. Read [Left hand d, b, and l](#left-hand-d-b-and-l) and complete the drill (**20 minutes**)
6. Attempt the [test](#chapter-5-test) (**20 minutes**)
   * Practise as needed

Remember to take breaks!

# Useful links

* [`lapwing-base.json`](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-base.json)
* [`lapwing-uk-additions.json`](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-uk-additions.json)
* [Typey Type custom lessons](https://didoesdigital.com/typey-type/lessons/custom/setup)
* [Basic single syllable words drill](practice/5-cvc.txt)
* [Basic left hand single syllable words drill](practice/5-single-syllable-basic-left-hand.txt)
* [Single syllable words with `EU` drill](practice/5-single-syllable-EU.txt)
* [Single syllable dbl words drill](practice/5-single-syllable-dbl.txt)
* [Chapter 5 test](practice/5-test.txt)

# Lapwing dictionary
So far, we have just been using Plover as is, without adding our own dictionaries to it. As this series is about learning Lapwing theory, it's important that we add the correct dictionary.

You can download the dictionary by right clicking [this link](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-base.json) and selecting "save link" (or "download link" or something similar) and saving the dictionary to a convenient location on your computer.

Next, in the Plover main window, click on the green plus button:

![](img/5-load-dictionary.png)

Select "Load dictionaries" and you will be greeted with a window to select the `lapwing-base.json` file that you downloaded earlier. Next, click on "main.json" and press the red X button to delete it from your dictionary stack. Do the same for commands.json.

You should now only be left with `lapwing-base.json` and `user.json`. Select user.json and move it above `lapwing-base.json` using the blue arrow keys.

You may also download the [uk-additions dictionary](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-uk-additions.json) and add it **above** `lapwing-base.json` if you want alternative UK spellings.

 > Note that lapwing is unfortunately North American centric and this dictionary does not do a great job at accounting for pronunciation differences, nor does it prioritize British spellings. This combination of the base dictionary and the UK additions is a good compromise for those who use both spellings frequently (for example, Canadians and Australians).

## Relocate the number key

On professional steno machines, there is a long key that runs at the very top of the steno layout (called the number bar). It is in a somewhat awkward location, but for most mainstream steno theories, it doesn't matter; it is only used for writing numbers.

![](img/5-professional-machines.png)

However, Lapwing theory uses the number key quite extensively (especially in proper nouns) and therefore puts it in a more convenient location. Lapwing removes one of the redundant `S` keys on the left and replaces it with the number key.

![](img/5-top-s-number.png)

This key is not configured by default, so you will have to change it yourself. In the main window of Plover, go to configure → machine.

Scroll down to the keymap, and change either `S1` or `q` to `#` depending on whether you are using Gemini PR or keyboard as the machine.

![](img/5-top-s.png)

Triple click on the cell next to the key to open the dropdown. From there, you will be able to change the action to `#`.

## Optionally install the last_translation plugin

 > This plugin allows you to repeat the last translation via a single-stroke outline. In `lapwing-base.json`, this outline is simply pressing the number key on its own: `#`.

In Plover, go to tools → plugins manager, and install the "plover-last-translation" plugin. Once this is done, make sure to restart Plover by pressing the "restart" button.

# Typey Type

We will now use Typey Type for drilling. The benefit of Typey Type is that you can upload custom lessons with their own custom outlines.

![](img/5-typeytype.png)

[Click here to access Typey Type shown above](https://didoesdigital.com/typey-type/lessons/custom/setup)

Lessons in this series will be provided as links to text files. Left clicking on these links will display the contents of each lesson. Copy and paste the entire file (`Ctrl + A` or `Cmd + A`  to select the whole page) into the text box above. After that, press "Start custom lesson".

**Make sure to sort the words randomly on the right hand side.**

![](img/5-tt-random.png)

You may tweak additional settings to your liking, but the defaults are perfectly fine.

If you would like to try this out, here is one example of a lesson:

[Click here to access a sample lesson](practice/5-cvc.txt)

# Basic phonetics—single syllable words

In the previous chapter's test, you had to write all the different combinations of strokes that involve a left hand consonant, a vowel, and a right hand consonant. You may have noticed that some of these strokes actually resemble words like `POT`, `TAP`, and `HUT`. In Lapwing theory, this is exactly how you would write the words "pot", "tap", and "hut", respectively.

The reason for this is:

**Every key represents the sound it is labelled with (unless it is part of a chord).**

> A chord refers to a group of letters that, together, represent a single consonant or vowel sound. `POT`, `TAP`, and `HUT` are strokes, not chords, since they contain more than a single consonant or a vowel.

> NOTE: this definition of a chord isn't universal in steno theories or even learning resources within the same theory. This is not very important, but do keep it in mind if you encounter a disagreement with another fellow stenographer.

Thus, here are some examples of some basic words you can write just by knowing the layout:

* cat `KAT`
* rub `RUB`
* purr `PUR`
* rough `RUF`

Those last two words may have been a little bit tricky as they are spelled using multiple vowel letters. Here are some rules for dealing with short vowels:

1. **If a word is spelled using a single vowel, simply use the vowel key that spells the word.**

2. **If a word is spelled using multiple vowel letters that (together) are pronounced as a single short vowel, use the vowel key that corresponds to the sound.**

> There are some exceptions to these rules, but try not to worry about this at the moment.

## Different vowels with `-R`?

The words "purr" and "rub" have phonetically different vowels and yet still use the same vowel keys.

This is not limited to the `U` vowel; for example, we see this in:

* `AR` as in "c<ins>ar</ins>"
* `TOR` as in "t<ins>or</ins>e"
* `ER` as in "p<ins>er</ins>"
* `UR` as in "p<ins>urr</ins>"

Remember that with short vowels, we care more about their spelling and not so much about how they are pronounced (rule 1 above). We essentially treat the `-R` as a consonant even though its inclusion with a vowel key subtly changes the sound.

## Section practice material

[Basic single syllable words drill](practice/5-cvc.txt)

# Steno order

Looking at the steno layout, why is it that you *must* write the word "car" using the left `K`, and the right hand `-R`?

![](img/1-layout.png)

The answer is **steno order**.

![](img/5-order.png)

Sounds you make on the layout are supposed to follow this order.

#STKPWHRAO*EUFRPBLGTSDZ

Therefore, the only correct way to write the word "car" would be  `KAR`.

#ST<ins>K</ins>PWHR<ins>A</ins>OEUF<ins>R</ins>PBLGTSDZ

The following would be incorrect:

![](img/5-kra.png)

This stroke above is actually `KRA`.

> You'll learn later that it is okay to violate steno order as a briefing technique, but for now, treat steno order as something that should never be broken.

While you don't have to memorize steno order explicitly, you should be able to break sounds into steno strokes that follow steno order. This may sound difficult, but with time and practice this will come quite naturally.

## Impossible single syllable words

Here are some examples of single syllable words that you cannot write in one stroke as the sounds do not fall in steno order.

* trust
   - Closest would be `TRUTS`
   - #S<ins>T</ins>KPWH<ins>R</ins>AO*E<ins>U</ins>PBLG<ins>TS</ins>DZ
* turf
   - Closest would be `TUFR`
   - #S<ins>T</ins>KPWHRAO*E<ins>UFR</ins>PBLGTSDZ

Try to convince yourself that you cannot write these words in one stroke, despite the fact that all the sounds can be found on the layout (refer to the diagram above to see this more visually). Do not worry about how to actually write these words right now—you will later learn theory that covers these situations.

# Combining single left hand keys

Before even learning some of the more complicated chords, there are some sounds on the left hand that can be combined together quite intuitively.

* `ST` as in "<ins>st</ins>op"
* `SK` as in "<ins>sc</ins>ar"
* `SP` as in "<ins>sp</ins>ot"
* `SH` as in "<ins>sh</ins>op"
* `TH` as in "<ins>th</ins>ug"
* `TR` as in "<ins>tr</ins>ap"
* `KH` as in "<ins>ch</ins>ug"
* `KR` as in "<ins>cr</ins>op"
* `PR` as in "<ins>pr</ins>at"

> `KH` for "ch" might not be immediately obvious, but just remember that `K` is used for the "hard c" sound. Thus, if you accept that `K` can represent the letter "c", then combining it with the `H` key makes some sense.

## Section practice

[Basic left hand single syllable words](practice/5-single-syllable-basic-left-hand.txt)

# The missing short vowel

There are 5 short vowels, and you may have noticed that there is no "I" key. It's instead chorded with `EU`.

![](img/5-eu.png)

## Examples

* pit `PEUT`
* kill `KEUL`
* fit `TPEUT`
* lip `HREUP`
* fir `TPEUR`

> Again, with `TPEUR`, the addition of the `-R` key changes the vowel subtly, but that is accepted within our short vowel rules.

## Section practice
[Single syllable words with `EU`](practice/5-single-syllable-EU.txt)

# Left hand d, b, and l

* `TK` is "d" as in "<ins>d</ins>ab"
* `PW` is "b" as in "<ins>b</ins>ot"
* `HR` is "l" as in "<ins>l</ins>et"

![](img/5-dbl.png)

## Examples

* dad `TKAD`
* bar `PWAR`
* lap `HRAP`
* bled `PWHRED`

## Mnemonics

> Feel free to come up with your own or even suggest some!

1. Each of these chords are simply two keys in a column
   * `TK` is pressed by the left hand ring finger
   * `PW` is pressed by the left hand middle finger
   * `HR` is pressed by the left hand index finger
2. Think "DBL"
   * <ins>d</ins>ou<ins>bl</ins>e (these are *double* keys)
     * From [Art of Chording](https://www.artofchording.com)
   * <ins>d</ins>eci<ins>b</ins>e<ins>l</ins>
   * <ins>d</ins>ata<ins>b</ins>ase <ins>l</ins>over

## Section practice
[Single syllable dbl words](practice/5-single-syllable-dbl.txt)

# Chapter 5 test

This chapter's test consists of all the practice drills you have done so far in this chapter. Make sure your settings are configured as such:

![](img/5-test-settings.png)

* Limit word count: 45
* Start from word: 1
* Repetitions: 3
* Sort: random
* Show hint for every word: unchecked
* Hide hint on last repetition: unchecked
* Show hint on misstroke: checked

[Click here to access the chapter 5 test](practice/5-test.txt)

## Recommended completion goal

**Aim for 10–20 WPM with 90% accuracy.**

**You may use the test material as practice!**
