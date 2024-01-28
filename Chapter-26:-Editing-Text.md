**Chapter 26 of 26**

Lapwing contains some limited movement commands by default. However, if you want to switch to steno full time, you will have to incorporate another method for movement. This chapter goes over the default movement commands in `lapwing-base.json` as well as some additional methods you can use.

# Installing plugins

Beyond basic movement, several other advance techniques require installing plugins. To do this, open the main window of Plover. Click on "Plugins Manager" under the "Tools" menu. There, you can select plugins you want to install. Make sure you restart Plover afterwards either by pressing the restart button, or manually quitting Plover and starting it again. Just closing the main window will not quit Plover—you will have to click "Quit Plover" when you right click the icon in the taskbar, or in the "File" menu.

![](img/26-plover-dict-commands.png)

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
| `#TPH-RPG` | Page up ![](img/26-page-up.png) |
| `#TPH-FBL` | Page down ![](img/26-page-down.png) |

You can think of the `-RPBG` as an arrow key cluster and `#TPH` as a starting chord.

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

Instead of writing `#TPH*R/#TPH*R/#TPH*R/#TPH*R`, you can also use the number key to repeat the last outline: `#TPH*R/#/#/#`. Make sure the `plover-last-translation` plugin is installed (see above for instructions on how to install plugins).

### MacOS commands

Replace all occurrences of "Control" with "Alt" in the movement commands if you are on macOS.

## Modal movement

### Modal dictionaries

Moving around a document can be quite tedious especially with such a long starting chord like `#TPH`. One way to make movement easier is to use modal dictionaries. A modal dictionary is like a temporary dictionary that can be turned on and off with an outline in addition to outputting a translation.

With a modal movement dictionary, writing a regular movement stroke will turn the dictionary on. This dictionary contains the movement strokes but with the `#TPH` chord removed. This way, when you write a full stroke for the first movement command, you can write subsequent movement strokes using only the right hand. To turn off the modal dictionary, you would just right an outline that is not a movement command.

![](img/26-modal-movement.gif)

These dictionaries require the `plover-modal-dictionary` plugin. You can download the modal movement dictionary [here](https://github.com/aerickt/steno-dictionaries/blob/main/movement.modal). Add it to your dictionary stack like any other, and make sure it is above `lapwing-base.json`.

> NOTE: This plugin is incompatible with some plugins such as plover-clippy. The creator has expressed that it is a bit of a hacky plugin.

### Semi-modal movement

If you do not want to use modal dictionaries, you can also use the [semi-modal movement dictionary](https://github.com/aerickt/steno-dictionaries/blob/main/semi-modal-movement.json). This also contains movement strokes without the left hand starting chord.

You can download the dictionary from the link above and make sure you add it to the top of your stack. Uncheck the box so that it is disabled by default. The idea is that you can enable this dictionary only when you need to move the text cursor.

To do this, you will need to install the `plover-dict-commands` plugin. Next, you will need to add a toggling entry to one of your dictionaries:

![](img/26-semi-modal-movement-entry.png)

Now, whenever you want to move the text cursor without having to use a left hand starting chord, just write `SKWR` (or whatever stroke you chose) and then `SKWR` again when you're done.

## First-up chord send and chord repeat

Quick video introducing these two firmware mods: [https://youtu.be/UMGT-qyJeJk](https://youtu.be/UMGT-qyJeJk).

### First-up chord send

Steno keyboards send stroke information to Plover once all keys have been released. You can test this out for yourself. Hold down `S` and press other keys on the steno layout. Plover will not receive any strokes as long as `S` (or any other key) is being held down. Once every key has been released, Plover will register the stroke.

Alternatively, you could have your keyboard send stroke information once the first key has been released. This is what "first-up chord send" refers to: stroke information is sent to Plover as soon as the first key has been released. This is very useful for repeating movement keys without using a separate dictionary or pressing the entire stroke each time.

By holding down the left hand starter chord, you can tap a right hand key repeatedly to move the cursor multiple times. In fact, as long as the left hand starter chord is being held, you can tap any of the right hand movement chords.

![](img/26-first-up-movement.gif)

However, there are two caveats with this technique: firstly, it involves modifying your keyboard's firmware. Secondly, it may cause your accuracy to drop if you're writing fast. Personally, wrong strokes are very often detected by Plover when I try to use first-up chord send. It may be that my writing is sloppy and I am not too careful and deliberate about my stroke actions, but I have not been able to get used to this firmware mod.

### Chord repeat

Chord repeat works a lot like holding down a key on a regular keyboard. However, as we often hold chords when we hesitate, it is more useful to double tap a chord and hold to signify that we want to repeat the chord.

![](img/26-chord-repeat.gif)

This technique also requires modifying your keyboard's firmware. Unlike first-up chord send, I do recommend this and find it very useful.

### Ecosteno, Multisteno, Splitography, Uni v3

For these keyboards, prebuilt firmware binaries for these mods are available at Josh Gram's [steno-firmware](https://github.com/JoshuaGrams/steno-firmware) repository.

Flashing these firmware files are beyond the scope of this page, and instructions differ from keyboard to keyboard and machine to machine. On Linux, flashing the Multisteno is relatively straightforward as long as `dfu-util` is installed. I use the following command (where "noll_multisteno.bin" is the binary):

```
sudo dfu-util -d 1eaf:0003 -a 2 -D "noll_multisteno.bin"
```

### Javelin compatible devices

[Javelin](https://lim.au/#/software/javelin-steno) is a steno engine that is contained within a keyboard's firmware. This allows the keyboard to act a steno writer without having to install Plover on the host machine. It is very useful for using steno on multiple devices without having to worry about installing Plover or syncing dictionaries; the entirety of the translation from steno strokes to text happens on the keyboard itself.

Javelin is compatible with several steno keyboards such as the Uni v4 and the Polyglot. It is much easier to create custom firmware builds and flash binaries to these keyboards via the Javelin Steno Firmware Builder. By checking the "Show expert options" at the very top of the page, you have the option of enabling first up chord send and/or repeat.

If you don't intend to use Javelin's embedded steno capability, you can also still use Plover with keyboards that have Javelin firmware. For each keyboard, you will have to press a key combination to switch it into Gemini PR for usage with Plover.

# Copying, pasting, and deleting text

Copying and pasting of text is done by simply emulating the `Ctrl+C` and `Ctrl+V` shortcuts. Using Abby's left hand modifiers, this would be `KHR/KR` and `KHR/SR` respectively. The same goes for cutting text.

The following table lists a few helpful strokes for deleting text. It is important to note that using these strokes will mess up any undo history with the `*`.

| Outline | Translation | Description |
| ---- | ---- | ---- |
| `PW-FP` | `{#BackSpace}{^}` | Backspace |
| `PW*FP` | `{#Control(BackSpace)}{^}` | Backspace the last word (change translation if you're on Mac) |
| `TKHR` | `{#Delete}{^}` | Delete the next character |
| `TKHR*` | `{#Control(Delete)}{^}` | Delete the next word |