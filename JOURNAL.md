---
title: "ham-psu"
github: "AndrewJ-25/ham-psu"
description: "converting an old PC PSU into a power supply for an HF rig"
created_at: "2026-12-14"
total_time: "2h"
---

# December 14th, 2026: First journal entry!

**Total time spent: 02:00**

My first session working on this project was mostly given to research.

### A quick overview of what this project aims to achieve:

I recently aquired an HF ham transceiver - it's a Xiegu G90s (20A transmit power) (similar to the G90 but with Chinese firmware with more available frequencies:3)

I'm hoping to repurpose the Power Supply Unit from an old Dell (Model PC7036) to power my HF rig. The PSU outputs a stable 12V and has an acceptable current rating: perfect for my radio. However, there are some things I need to add:

- fuse to protect the G90
- analogue voltmeter to detect voltage drops during transmit
- choke on the DC output to filter out any switching noise
- LC filter on output (I may or may not need this)
- a pretty enclosure to hold the PSU and extra parts

This is not an exhaustive list, and I may find out later that there are more features that are necessary.

### Notes
I'm not sure if I'll need a load resistor on the 5V rail. Some PSUs regulate all the rails together - in which case I'll need one. 

When plugged in, the PSU is on standby mode: voltage is only supplied to the 5V rail. One of the pins needs to be pulled low for the other rails to be activated. I'll achieve this with a toggle switch which I'll use as the PSU's main power switch. I could simply solder it to ground and install a "master" power switch, however this involves opening the PSU and messing with mains voltage.

I only need to expose the 12V rails to power the radio, but I will also expose the 5V and 3.3V rails in case I want to power peripherals/ use the PSU for purposes outside of ham radio. I could even give it a USB socket!

For output I could include both Anderson Powerpole connectors and binding posts.

### Purpose of this project
Why did I begin this project? Because I want to get on the air to chat with my international friends! However I'm also doing this for the sake of education. I spent a fair amount of time while writing this journal getting used to VIM and re-memorising markdown symbols.

I have a little note above my monitor now!

<remember to put image here>

I'm designing this project around a PSU I already have, however when I ship it I hope that someone with a different PSU can still find my work useful. Most computer PSUs are similar in size anyway, so this project can easily be modified to fit other PSUs.

### Links:

Here are some links I found useful.

https://www.cpumedics.com/hp-pc7036-300w-power-supply-for-hp-dc5700-dc5750-dc5800-dc5850-xw4550-xw4600/

- Here you can buy my model

https://www.arrl.org/files/file/Technology/tis/info/pdf/0205035.pdf

- A magazine article that's older than me. I found this very helpful. This is very barebones and my project will be more souped up than this.

https://soliloquyforthefallen.net/?p=931

- blog post

https://www.youtube.com/watch?v=5ZNRGGY1JAo

- gosh this is very skimpy!

I think I'm getting used to vim now:3. Next time I will look into LC filters and start work on cad. I also need to find a way to preview markdown, preferably in my terminal, without pushing to github or firing up my IDE which eats all my ram. I may also mess with my vim config.

# December 15th, 2026: Customising my vim config and researching LC filters

**Total time spent: 1h**

I followed this useful guide to customise my .vimrc:

https://www.freecodecamp.org/news/vimrc-configuration-guide-customize-your-vim-editor/

Now I have line numbers, syntax highlighting and other useful features. I also installed a plugin which lets me open a live preview of markdown in my default browser. This is very helpful as I no longer need to push to github to see my markdown only to find that some part isn't rendering properly.

**Now lets actually do some work on the project!**

# December 15, 2026: Created project on fabricate website.
<!-- fabricate:entry 6424 -->

Gosh I didn't realise I was supposed to journal on here! So far I've been journalling from my terminal then pushing to github.
![](https://fabricate.hackclub-assets.com/e61adc12306cc03cf27a38a8dd8ce88e55372fb27a09fec9d46b894bf0493c65/image-png/image.png)
I wonder if what I write here gets appended to JOURNAL.md automatically?

Adding the 2h I spent doing research yesterday.

**Total time spent: 2h**
