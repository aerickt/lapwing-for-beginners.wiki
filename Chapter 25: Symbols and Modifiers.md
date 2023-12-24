**Chapter 25 of 26**

Basic punctuation and Plover commands were covered in [chapter 19](https://github.com/aerickt/lapwing-for-beginners/wiki/Chapter-19:-Punctuation-and-Commands) but writing other symbols was not. Lapwing theory really only covers writing English prose, and so symbols is beyond its scope. However, instead of adding every symbol to your dictionary, there are preexisting ones that you can download and use. The same goes for writing keyboard shortcuts, also called "modifiers".

On this page, I've listed other dictionaries that I use for symbols and shortcuts. It's difficult to learn these by drilling them, so instead I recommend referring back to the documentation pages or the graphics made by @sammdot whenever you need to. Printing the graphics out and attaching them to your wall is also very handy.

# Python dictionaries

Most dictionaries for writing symbols and modifiers use python dictionaries. In contrast to JSON or RTF dictionaries (which are essentially just lists of outlines and their translations), python dictionaries generate their translations "on the fly". When an outline is received, the python dictionary translates each part of the outline and determines how to combine them all in one translation. This is useful for systematic dictionaries where a cluster of keys can represent "modifications" to the main translation.

First, be sure to install the plover-python-dictionary plugin. In Plover's main window, go to Tools → Plugins Manager. Once the window pops up, scroll down until you see "plover-python-dictionary". Press install, and remember to press the "restart" button after it has finished.

# Emily's symbols dictionary

[Emily's symbols dictionary](https://github.com/EPLHREU/emily-symbols/) allows you to write any symbol available on a regular keyboard. In one stroke, you can control the spacing, repetition, and capitalization of the next word.

## Installation

To download this dictionary, go to: [https://github.com/EPLHREU/emily-symbols/blob/main/emily-symbols.py](https://github.com/EPLHREU/emily-symbols/blob/main/emily-symbols.py). Press the download button shown below and save the file in a convenient location (same folder as `lapwing-base.json` will suffice).

![](img/25-emily-symbols-download.png)

Then, you can add this dictionary to Plover using the "Load Dictionary" button.

![](img/5-load-dictionary.png)

## Usage

Emily's symbol dictionary uses a unique starting chord on the left `SKWH`. This chord does not represent a useful sound in English, so we can be sure any outline with this chord on the left hand side will not conflict with any preexisting words.

The right hand determines which symbol to write as well as the repetition. The left hand vowels control the spacing.

![](https://steno.sammdot.ca/emily-symbols.png)

So, to write `!!!! ` (space on the right side and next word capitalized) you would use `SKWHO*FRTS`.

Breaking down this stroke looks like this:

1. `SKWH` left hand starting chord
2. `O` insert space on the right
3. `*` capitalize the next word
4. `-FR` chord for the exclamation mark
4. `-TS` repeat 4 times

# Emily's modifiers dictionary

## Installation

Download the dictionary [here](https://github.com/EPLHREU/emily-modifiers/blob/main/emily-modifiers.py). And follow the same steps above to add it to Plover.

## Usage

[Emily's modifier dictionary](https://github.com/EPLHREU/emily-modifiers/) lets you write any shortcut available on a regular keyboard. It uses `-LTZ` as a right hand ending chord. As this is a very rare chord, we can sure that any outline including this chord does not conflict with any other words. The Ctrl, Shift, Alt, and Super (Windows) keys are pressed with the right index and middle finger and the letter or symbol is pressed with the left hand.

![](https://steno.sammdot.ca/emily-modifiers.png)

To write `Ctrl+Shift+C` you would write `KR-FRLTZ`.

Breaking down this stroke looks like this:

1. `-LTZ` right hand ending chord
2. `-FR` chord for Ctrl and Shift
3. `KR` chord for C

# Abby's left hand modifiers dictionary

[Abby's left hand modifiers dictionary](https://github.com/Abkwreu/plover-left-hand-modifiers/) allows to write shortcuts with only one hand. Each shortcut is written using two strokes on the left.

## Installation

Download the dictionary [here](https://github.com/Abkwreu/plover-left-hand-modifiers/blob/main/abby-left-hand-modifiers.py). And follow the same steps above to add it to Plover.

## Usage

To write `Ctrl+V` you would write `KHR/SR`.

Breaking down this outline looks like:

1. `KHR` chord for Ctrl
2. `SR` chord for V

See the [readme](https://github.com/Abkwreu/plover-left-hand-modifiers/#abbys-left-hand-modifiers-dictionary) for more details.
