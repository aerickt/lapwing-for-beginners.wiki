**Chapter 25 of 26**

Lapwing contains some limited movement commands by default. However, if you want to switch to steno full time, you will have to incorporate another method for movement. This chapter goes over the default movement commands in `lapwing-base.json` as well as some additional methods you can use.

# Movement

## Basic movement

Here's a table of all basic movement commands:

| Outline | Description |
| ---- | ---- |
| `#TPH-R` | Left arrow key ![](img/26-left.png) |
| `#TPH-P` | Up arrow key ![](img/26-up.png) |
| `#TPH-B` | Down arrow key ![](img/26-down.png) |
| `#TPH-G` | Right arrow key ![](img/26-right.png) |
| `#TPH-FR` | Home ![](img/26-home.png) |
| `#TPH-LG` | End ![](img/26-end.png) |
| `#TPH-FPL` | Top (Ctrl+Home) ![](img/26-top.png) |
| `#TPH-RBG` | Bottom (Ctrl+End) ![](img/26-bottom.png) |

The you can think of the `-RPBG` as an arrow key cluster and `#TPH` as a starting chord.

![](img/26-arrow-keys.png)

### Moving word by word

You can normally move word by word by pressing `Ctrl` and an arrow key on a regular keyboard. Using Lapwing, you can do this with `#TPH-RB` and `#TPH-BG`.

| Outline | Description |
| ---- | ---- |
| `#TPH-RB` | Left by one word ![](img/26-left-word.png) |
| `#TPH-BG` | Right by one word ![](img/26-right-word.png) |

### `-TS` repetition

You can repeat a movement key command up to 4 times in one stroke by including a combination of `-T` and `-S`.

| Repetition | Key |
| ---- | ---- |
| 1 | ` ` |
| 2 | `-S` |
| 3 | `-T` |
| 4 | `-TS` |

For example, `#TPH-GT` would move the cursor to the right by three characters and `#TPH-BGT` would move the cursor to the right by three words.

### Selection

To select text, simply include the `*` key in a movement command. Repeating the same command works for incrementing your selection. For example, `#TPH*R/#TPH*R/#TPH*R/#TPH*R` will select the 4 letters to the left.

### Repeat the last command

Instead of writing `#TPH*R/#TPH*R/#TPH*R/#TPH*R`, you can also use the number key to repeat the last outline: `#TPH*R/#/#/#`. Make sure the `plover-last-translation` plugin is installed.

### MacOS commands

You will have to change around some of the modifiers in the translations for these to work on macOS—specifically those involving moving word by word and selection. Unfortunately, I am not familiar with macOS to provide exact detailed instructions on what to change.

## Modal movement

Moving around a document can be quite tedious especially with such a long starting chord like `#TPH`. One way to make movement easier is to use modal dictionaries. A modal dictionary is like a temporary dictionary that can be turned on and off with an outline in addition to outputting a translation.

With a modal movement dictionary, writing a regular movement stroke will turn the dictionary on. This dictionary contains the movement strokes but with the `#TPH` chord removed. This way, when you write a full stroke for the first movement command, you can write subsequent movement strokes using only the right hand. To turn off the modal dictionary, you would just right an outline that is not a movement command.

![](img/26-modal-movement.gif)

These dictionaries require the `plover-modal-dictionary` plugin. You can download the modal movement dictionary [here](https://github.com/aerickt/steno-dictionaries/blob/main/movement.modal).

> NOTE: This plugin is incompatible with some plugins such as plover-clippy. The creator has expressed that it is a bit of a hacky plugin.

## First-up chord send and chord repeat

To do.

# Copying, pasting, and deleting text

Copying and pasting of text is done by simply emulating the `Ctrl+C` and `Ctrl+V` shortcuts. Using Abby's left hand modifiers, this would be `KHR/KR` and `KHR/SR` respectively. The same goes for cutting text.

The following table lists a few helpful strokes for deleting text. It is important to note that using these strokes will mess up any undo history with the `*`.

| Outline | Translation | Description |
| ---- | ---- | ---- |
| `PW-FP` | `{#BackSpace}{^}` | Backspace |
| `PW*FP` | `{#Control(BackSpace)}{^}` | Backspace the last word (change translation if you're on Mac) |
| `TKHR` | `{#Delete}{^}` | Delete the next character |
| `TKHR*` | `{#Control(Delete)}{^}` | Delete the next word |