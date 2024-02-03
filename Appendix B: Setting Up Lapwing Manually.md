# Download the dictionaries

Download the `lapwing-base.json` dictionary by right clicking [this link](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-base.json) and selecting "save link" (or "download link" or something similar) and saving the dictionary to a convenient location on your computer.

Next, in the Plover main window, click on the green plus button:

![](img/5-load-dictionary.png)

Select "Load dictionaries" and you will be greeted with a window to select the `lapwing-base.json` file that you downloaded earlier. Next, click on "main.json" and press the red X button to delete it from your dictionary stack. Do the same for commands.json.

You should now only be left with `lapwing-base.json` and `user.json`. Select user.json and move it above `lapwing-base.json` using the blue arrow keys.

Repeat the same steps with the [lapwing numbers dictionary](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-numbers.json) if you are not planning on using an alternative number system. Place this dictionary **above** `lapwing-base.json` in your dictionary stack.

If you need UK spellings, repeat the same steps with the [uk-additions dictionary](https://raw.githubusercontent.com/aerickt/steno-dictionaries/main/lapwing-uk-additions.json). Keep this dictionary **above** `lapwing-base.json` (the order relative to the numbers dictionary does not matter).

> NOTE: if you make any changes to either of the Lapwing dictionaries, Plover will change the entries with the number key so that they contain numbers in the steno strokes (i.e. `#PWOB` → `3W0B`). If you do want this to happen, you should not be trying to add Lapwing dictionaries manually and should instead use the `plover-lapwing-aio` plugin.

# Relocate the number key

On professional steno machines, there is a long key that runs at the very top of the steno layout (called the number bar). It is in a somewhat awkward location, but for most mainstream steno theories, it doesn't matter; it is only used for writing numbers.

![](img/5-professional-machines.png)

However, Lapwing theory uses the number key quite extensively (especially in proper nouns) and therefore puts it in a more convenient location. Lapwing removes one of the redundant `S` keys on the left and replaces it with the number key.

![](img/5-top-s-number.png)

This key is not configured by default, so you will have to change it yourself. In the main window of Plover, go to configure → machine.

Scroll down to the keymap, and change either `S1` or `q` to `#` depending on whether you are using Gemini PR or keyboard as the machine.

![](img/5-top-s.png)

Triple click on the cell next to the key to open the dropdown. From there, you will be able to change the action to `#`.

# Install other required plugins

In Plover, click on the `Tools → Plugins Manager`. Select and install the following plugins:

* `plover-last-translation`
* `plover-stitching`

Once they have installed, make sure to restart Plover by pressing the "restart" button.