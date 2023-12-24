**Chapter 23 of 26**

# Basic phrase briefs

One word briefs like `SKP`, `T`, `TPH`, and `-T` can be quite useful especially as they can also be used in phrases.

Here is a non-exhaustive table of some common phrase briefs.

| Brief | Outline | Mnemonic |
| ---- | ---- | ---- |
| "is it" | `ST` | "is" + "it" |
| "is the" | `S-T` | "is" + "the" |
| "and the" | `SKP-T` | "and" + "the" |
| "and he" | `SKPE` | "and" + `E` |
| "and I" | `SKPEU` | "and" + `EU` |
| "and you" | `SKPU` | "and" + "you" |
| "at the" | `TE` | a**t** th**e** (this one is quite arbitrary) |
| "it is" | `T-S` | "it" + `-S` |
| "in the" | `TPH-T` | "in" + "the" |

Again, if you come across a phrase that you think could be briefed, try looking it up first. If an outline is not available, this is where you should add your own!

Lapwing doesn't contain many phrase briefs (compared to other theories), but this is because I recommend learning a phrasing system like Jeff's phrasing.

# Jeff's phrasing

To add Jeff's phrasing to Plover, first go to the plugins manager and install the `plover-python-dictionary` plugin. Make sure to restart Plover after installation has completed by using the `Restart` button or manually quitting Plover by going to `File` → `Quit Plover` in the toolbar. Just closing the main window is not enough.

After you have done that, download Jeff's phrasing by right clicking on [this link](https://raw.githubusercontent.com/jthlim/jeff-phrasing/main/jeff-phrasing.py) and selecting `Save link as` or similar in your browser. If you are on Windows, make sure that you save this as a python file and not as a text file, otherwise you will may not be able to add it to Plover.

Once you have saved the python file to somewhere on your computer, go to the Plover main window and press the green plus button on the bottom. Click on `Load dictionaries` and select the python file you had saved earlier. You should now be ready to start learning Jeff's phrasing!

## Basics

Jeff's phrasing is a Magnum-esque phrasing system that allows you to write phrases involving pronouns and verbs.

In its most basic form, these are some phrases you can write:

 - I go
 - she does
 - he wants
 - they need
 - we find
 - it runs

Jeff's phrasing works by having pronoun chords on the left side, and verbs on the right side.

While this does mean that a lot of the chords are quite arbitrary (since you don't have vowels to work with), the speed boost you can achieve is well worth it. This is especially the case as Jeff's phrasing is quite extensive.

| Pronoun | Chord |
| ---- | ---- |
| I | `SWR` |
| she | `SKWHR` |
| he | `KWHR` |
| they | `TWH` |
| we | `TWR` |
| it | `KPWH` |

If you try these chords out on their own, you will find that they output the pronouns by themselves. However, these aren't particularly useful, so let's add in some right hand verbs.

| Verb | Chord |
| ---- | ---- |
| go | `-G` |
| find | `-PBLG` |
| want | `-P` |
| need | `-RPG` |

To write a phrase, you just have to combine a pronoun chord and a verb chord. Try some of phrases out!

* `SWR-RPG` I need
* `SKWHR-RPG` she needs
* `TWH-P` they want
* `KPWH-P` it wants

Notice how Jeff's phrasing automatically conjugates the verb by adding an ending "s" where appropriate.

If you want to see all of the possible verbs and ending chords, take a look at [the documentation](https://github.com/jthlim/jeff-phrasing#verbs-and-suffix-words).

### Past tense verbs

If you want to write a phrase like "I needed", you only need to add the `-D` key to indicate past tense.

* `SWR-RPGD` I needed
* `SKWHR-RPGD` she needed
* `TWH-PD` they wanted
* `KPWH-PD` it wanted

### Negation

If you want to negate a phrase, use the asterisk key. You can also combine this with the `-D` key.

* `SWR*RPGD` I didn't need
* `SKWHR*RPG` she doesn't need
* `TWH*P` they don't want
* `KPWH*PD` it didn't want

### Modifier words

You can add in some modifier words in addition to any of the other negation or tense features.

| Modifier word | Chord |
| ---- | ---- |
| can | `A` |
| shall | `O` |
| will | `AO` |

* `SWRORPGD` I should need
* `SKWHRAORPG` she will need
* `TWHO*PD` they shouldn't want
* `KPWHOP` it shall want

## Advance usage

[The documentation](https://github.com/jthlim/jeff-phrasing) lists out a lot more features that I have not outlined in this page. I definitely recommend you keep it bookmarked if you want to learn this system. However, I myself have only learned what I have listed on this page plus a few more ending chords and I still find this system incredibly useful. If I get the time to learn the other features, I will update this page.