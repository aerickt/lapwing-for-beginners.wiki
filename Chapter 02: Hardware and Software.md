**Chapter 02 of 26**

Steno is unlike alternative keyboard layouts that can easily be switched in your operating system's settings. Steno requires specialized hardware and a steno engine that translates the keys you press into the words to be outputted. This chapter will go over both steno keyboards (hardware) and the software required.

# Steno Hardware

I would highly recommend you purchase a steno keyboard before starting to learn steno. Any of the ones listed on the [supported hardware wiki page](https://github.com/openstenoproject/plover/wiki/Supported-Hardware#commercially-available-hobbyist-machines) are really good; they will work for many years as you get faster.

$100 is a little steep for a simple keyboard, but that is unfortunately the price point for custom keyboards (like steno boards) which don't see much demand.

There are two reasons why specialized keyboards are needed for steno. First of all, regular keyboards have row stagger which makes it really hard to vertically press two keys at once with the same finger. Second of all, most keyboards lack n-key rollover: the ability to detect multiple simultaneous key presses. Generally, you'll find keyboards are only able to detect two to six key presses at once.

![Most fingers are responsible for multiple keys. Often you will have to press two keys with the same finger by pressing in between the keys.](img/2-key-positions.png)

That being said, the first steno board I ever used was an NKRO keyboard that I bought for $30 used. It came with loud and heavy 60 gram switches. As you'll often be pressing around 6 keys per stroke, you want to have very light keys. With this cheap keyboard, I could only steno for about a minute before my wrists started burning. 

For comparison, professional steno machines have tension mechanisms that bottom out at as low as 10 grams regardless of how many keys are pressed.

If you do choose to use a regular keyboard for learning steno, make sure you know where the correct key positions are. I'd recommend printing out or keeping a graphic like this handy:

![](https://cdn.discordapp.com/attachments/136953735426473984/856464615469875200/Keyboard_Mapping.png)

If possible, I would also recommend flipping the top row of keycaps to bring the top row a little closer to the bottom row. This helps a lot with pressing two keys vertically:

![](img/2-inverted.png)

It is definitely possible to learn theory with a regular keyboard (even one that doesn't support n-key rollover) but it might be frustrating depending on your patience.

# Steno Software

To get started learning steno, you're going to need to install [Plover](https://github.com/openstenoproject/plover/), a free steno software that is aimed towards hobbyists.

Head on over to the [releases](https://github.com/openstenoproject/plover/releases) page and scroll down until you see "assets". Open the dropdown and click on the file that applies to your operating system.

* For Linux, click on "Linux: AppImage".

* For macOS, click on "macOS: Disk Image".

* For Windows, click on "Windows: Installer".

![](img/2-download.gif)

Next, make sure to follow the installation guide [here](https://github.com/openstenoproject/plover/wiki/Installation-Guide#installation). There are certain steps involved, especially for Linux and Mac users, which you must follow to get Plover working.

Once you open Plover, you should have a window that looks like this:

![](img/2-main-window.png)

Next, you should set up your hardware properly (make sure you follow the guides that come with your product or ask for help in the [Plover Discord server](https://discord.gg/dwcvZXVAgA)). If you are having trouble, take a look at [this video]() describing how to get a Gemini PR device working with Plover. The steps shown in that video will work for all hobbyist steno keyboards.


On the other hand, if you are using a regular keyboard, just set the machine to "Keyboard" and set Plover's output to "Enabled".

> On macOS, you will need to enable assistive permissions for Plover to correctly output (see the installation guide). Sometimes, you may also need to remove Plover from the list and add it back (especially after updates).

## Default Plover dictionaries

If you have Plover up and running, you may notice three dictionaries present by default: `user.json`, `commands.json`, and `main.json`.

`user.json` is empty. It is meant to be your dictionary to add entries to such as briefs, custom keyboard shortcuts, or just words you find lacking in the main dictionary.

`commands.json` is the dictionary that contains some Plover commands such as toggling Plover on and off as well as keyboard shortcuts like ctrl+c and ctrl+v for copy and paste.

`main.json` is the main dictionary that contains English words and phrases. It has over 140,000 entries and follows a free theory that is called Plover theory (named after the software). There are plenty of resources for learning Plover theory. As you may know, this series is about learning Lapwing theory—though the basics can be applied to both. I would still recommend using a different resource for learning Plover theory if that is what you decide to learn.