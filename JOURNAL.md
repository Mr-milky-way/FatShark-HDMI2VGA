---
title: "Reverse Engineered HDMI2VGA board"
github: "https://github.com/Mr-milky-way/FatShark-HDMI2VGA/"
description: "Fatshark has a problem with their headsets: the hdmi to VGA adapter breaks all of the time. I kinda need it to work, so I'm reverse engineering the board and making it (mostly) better."
created_at: "2026-11-25"
total_time: "20h 6m"
---

# November 26, 2026: Started on the PCB (and a lot of other stuff)
<!-- fabricate:entry 3941 -->

I didn't really do 1 thing in particular, so get ready for some yap lol

---

## Teardown
I tore down some fatshark HD03 FPV goggles I have and took out the `HDMI2VGA` which I found out was V2.1 and was made in 2016 :0

![](https://fabricate.hackclub-assets.com/e658e5b23d8d2904f7bcfa20db7286c34e78bfdca384a525fdabfd95380f42c5/image-png/image.png)


(Not my image but is the same board)
![](https://fabricate.hackclub-assets.com/25e95e8252b3b16e2e07f63cfd68ff5076599962c2038657c079e4038ec9dc6e/image-png/image.png)

---
This board has some known problems with the HDMI to VGA part, it fries often for some reason, I think it's because a lack of diode protections on the VGA out lines, so it just fries the HDMI to VGA chip itself. It is either a diode blowing or the chip because the rest of the board works fine. But it just so happens that I need the HDMI to work for a future project. So step one is to fix the HD03 and I hear that fatshark support is kinda bad at mailing a replacement board so I'm reverse engineering the board instead and making it better (ideally).

## Pin mapping/Part Ident
I then went ahead and pulled up the pinout for the external part of the adapter bay (9 pin VRX header).
![](https://fabricate.hackclub-assets.com/4995680271c57d7ec4d278d97ca4b65f6459660534a6071d9489b1a526e2a662/image-png/image.png)


There is a ribbon cable connector on the board (16 pins 0.5mm pitch type B cable) and that is the main pinout I need to emulate. Once I had the pinout of the 9 pin VRX header I could start mapping some of them to the 16 pin ribbon connector (JP1).
```
VRX CLK  - JP1-11
VRX DATA - JP1-10
VRX NSS  - JP1-9
VRX CVBS - JP1-8
AUX1     - IDK
AUX2     - IDK
GND      - GND
NC       - NC
5V       - 5V
```
---
Then I moved on to the HDMI part, that was a bit harder. I identified the chip as a CH7101B and started looking for the VGA color lines.

HDMI part
![](https://fabricate.hackclub-assets.com/ce3087e3e26743bc2c130ff042a3eb62df4d85cccd5e1366c49060e7af9808af/image-png/image.png)

I found them, and then sat there confused for a little bit, this was about the time I found out that the board was 4 layers.
![](https://fabricate.hackclub-assets.com/c104af5355c6b086e2574b0f7a48e80b821176c966ef14e29fd8997b8d39c434/image-jpeg/PICT0004.jpg)

So I started looking up examples of the CH7101B  being used and found out that I should be looking for 3 inductors, probably right next to each other. And wouldn't you know it, they were hiding on `JP1-14`to `JP1-16`. But now I needed to know the colors common sense told me RGB, but this is FPV drones, common sense doesn't apply always. 

Inductors (`JP1-16` top)
![](https://fabricate.hackclub-assets.com/924a904b9dae340488c5ebb0b8d191957a4d166d8c6ecd64e560703c8d0a54c0/image-png/image.png)

So I used my multimeter and checked the resistance from `JP1-14` to `RDAC` (red out). It was near 0, so I moved it over to the `GDAC` and `BDAC` lines, on those it jumped up to ~7 Ohms. That told me `JP1-14` was red, and so I repeated the process for each of the color lines. It was in fact RGB.

---
Then I spotted that `JP1-12` and `-13` also headed down to the HDMI to VGA chip.
![](https://fabricate.hackclub-assets.com/6e52115abea6a5e4115bbca04f4af40db926281006ff00a98b44efa9de9d3c8d/image-png/image.png)

After some tracing the pin layout is now this:

```
JP1-1: UNK
JP1-2: UNK
JP1-3: UNK
JP1-4: UNK
JP1-5: UNK
JP1-6: UNK
JP1-7: UNK
JP1-8: VRX CVBS
JP1-9: VRX NSS
JP1-10: VRX DATA
JP1-11: VRX CLK
JP1-12: HSync
JP1-13: VSync
JP1-14: VGA COLOR R
JP1-15: VGA COLOR G
JP1-16: VGA COLOR B
```

So I went back and tried to re-plug the ribbon cable back into the `HDMI2VGA` board and thats when I found out it was broken, so I have to order a new one of those :(

---
## PCB work
Then because I wouldn't be able to find out the rest of the pins I got to work on the PCB in eagle. I created a few libs for some parts and followed my pinout(s) I found along with the example of the HDMI to VGA chip and got quite far in my opinion.
![](https://fabricate.hackclub-assets.com/29a61b6f733c87279f8d7a1528efda384842cbe306e7a5356a9f40bfaa66be0f/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9c9e327b9d9a3312af5d2e618115a718e171910bc83f65f1783d3455f9547a0e/image-png/image.png)


I kinda feel like even tho I was timing it (for the most part) this should have taken longer lmao

**Total time spent: 4h**

# November 27, 2026: More Reverse engineering work and some more PCB work
<!-- fabricate:entry 4084 -->

Bit shorter of a devlog than last time :)

## More hardware reversing

I wanted to try and find the remaining connections on the board (the first 7)
```
JP1-1: UNK
JP1-2: UNK
JP1-3: UNK
JP1-4: UNK
JP1-5: UNK
JP1-6: UNK
JP1-7: UNK
```
I found out pretty quickly that 1 and 2 where both for power +, which is VBAT.  Also that puts 3 for GND leaving us with just 4 left to find, which happens to be the very hard ones. If I had to bet it would be audio left and right, which I don't need, and prolly VGA `SDL` and `SDA` which I also don't think is needed.

Just to play it safe I wanted to check that I can just send video right into the DVR board and it would just work. So I soldered up a little test: 3 wires to a analog camera, but when I went to test turns out the ribbon cable is so broken it doesn't turn the LCD's on when it is plugged in :skull: I've ordered a new one though.

So with those 4 still unknown, I got to work on more of the schematic and some routing.

---
## Voltage regulation systems

I went ahead and added the voltage regulation systems, which consisted of 2 DC DC buck switching regulators. One to take `VBAT` down to 5V and one to take 5V down to 3.3V and 1.2V
![](https://fabricate.hackclub-assets.com/e85a0c1b9c340366443a04f1d90dbd25da11c27cef1296bf40c2aaf90663edb3/image-png/image.png)
![](https://fabricate.hackclub-assets.com/23d8cde36c41f5b3de1d7e154c3fc800edb50e8b25037c3151cafef9d3a08693/image-png/image.png)

I went with 2 DC DC buck switching regulators because I figure that EMI from them is not *that* bad and   they are WAYYY more efficient than the LDO's that are currently used

---
## More VGA stuff

I also went ahead and did some work on the VGA colors and sync
![](https://fabricate.hackclub-assets.com/23bb9a609cd3cde39350bc99245f4fd79676dadff2a9644646ddad0d7c0de877/image-png/image.png)


I'm pretty sure that this is really all I need since I don't care about sound and VGA `SDA` and `SCL` are not needed. I'm not fully sure tho, I need to do more research.

---
## Routing/Placing

Then I did a little bit of routing/placing. The HDMI port and VRX header need to be in the correct location, so I did that first. Then I did some basic routing for the HDMI port.
![](https://fabricate.hackclub-assets.com/9b053d78d35b7a61612bcfba30b3a2cc5fcf3f9ad25222be2aa14b3736151d34/image-png/image.png)

I also created the general shape of the board too, with the correct measurements

![](https://fabricate.hackclub-assets.com/de5698551c0be10c24fde8a64a3edc445fe081ee14200187ba578eef0098f399/image-png/image.png)

---
## Next Steps

I still want to find what `JP1-4` thru `JP1-7` are, that seems worthwhile. I also need to route, properly select, and place some placeholder parts. Goal is small, BUT also big enough for human assembly.

I might just email Fatshark about `JP1-4` thru `JP1-7` and pray.

**Total time spent: 4h 12m**

# November 28, 2026: PCB Routing
<!-- fabricate:entry 4170 -->

## Plans have changed

The last thing I said was 
> I still want to find what `JP1-4` thru `JP1-7` are

While that is true, I have run into quite a big problem: The board I'm reversing is broken and multi-layer. I can't see layers 2 and 3. Even if the board wasn't broken I don't have the tools to run an analysis of what they are.

However, before I send off this board to be made I will test if they are needed.

---
## Routing

So while I could I used this time to route the majority of the board on only 2 layers:
![](https://fabricate.hackclub-assets.com/a7fa8df3d05519259d0f6d7ffeaef9edd1d044cbe55e73f13cf9276103976636/image-png/image.png)
![](https://fabricate.hackclub-assets.com/99a0e8bd15f84802a52e9ed7f655af7957b9e1483d241ddbe8fa86def09a162c/image-png/image.png)
There is still a few things missing:
- Ribbon cable connector (still a placeholder)
- 1 Diode

---

## Bom work
I went ahead and put together a (mostly) complete BOM of the board, It's missing a few things, (like the PCB itself) but other than that it's done. :)

---

All I have to do now is change out my 2 placeholder parts with their real parts (I have to make the libs myself) :)
![](https://fabricate.hackclub-assets.com/ae3b1c20cc4001d79ac46b7b5a0e5f61e5940e10b172328e58090fcb327a6864/image-png/image.png)

**Total time spent: 2h 30m**

# December 13, 2026: Whoops!
<!-- fabricate:entry 6236 -->

## An IQ too High?
So the reason I started this project is because I thought the board was broken. While I was trying to find out what `JP1-4` thru `JP1-7` were for and if they were critical I moved over to the switch on the bottom and tried to figure out what that did. It is supposed to turn power on or off to the VRX module bay, but when I was switching it it wasn't turning it off. So I followed the traces and found out that it was to enable a IC of some sort. All documents on it seemed to be classified so I didn't know what it did. But after seeing some test points I determined that it was a voltage regulator for a 1.2V and a 3.3V line. Those the a voltages just so happen the line up with the logic levels of HDMI and VGA respectively.

As it turns out the RX switch toggles power to the HDMI to VGA chip, and I had it wrong, so the board works just fine.

I'm still going to finish out this project because I need to know what is what for an upcoming project

---
## New parts and routing
So after a little bit of testing I found out that `JP1-5` seems to have 5V on it, so that is hooked up to my 5V line. It *should* be fine to do so. I also replaced my placeholder ribbon connector with the real one.

![](https://fabricate.hackclub-assets.com/69baa2b47e11d15f2aba566b97c5a74b331e14844756fca5ef00a49e12a4adc7/image-png/image.png)

Now you might notice that I didn't find `JP1-4`, `JP1-6`, and `JP1-7`. They rest at a voltage of 0.1-0V which means that none of them are  `VGA_SDA` or `VGA_SCL`

My best bet is that `JP1-6` and `JP1-7` are the audio lines, but I don't have a module to test that, or a oscilloscope. As for `JP1-4` I have no clue.

I did add the switch for the power regulator though.

![](https://fabricate.hackclub-assets.com/07a371206a1062b1a1f0b30deafc0bd1f879da9a0f96dd7de102ff2f15f0cb21/image-png/image.png)


---
Now onto routing!

I had to move the voltage regulator down over to the newly added switch to make room for the correct ribbon cable connector.

Other than that it was pretty trivial

![](https://fabricate.hackclub-assets.com/ed8cdb3b5f7a8e86185fbf0f3827f1d1296562e92461e8167737c337d20ffea4/image-png/image.png)

Pretty even split of components on the sides (38 top and 40 bottom).

---

## Finishing Touches
It currently looks like this:

![](https://fabricate.hackclub-assets.com/15d6b812d11ca9c495aec7feaacf320a98503e5bae01117bae329b463f581770/image-png/image.png)
![](https://fabricate.hackclub-assets.com/722c1376bb32490298d17244a665d4897e2c79c98014a7035ea16c52ac4d9914/image-png/image.png)

Look at how unreadable those labels are! I want this to look good, I may make a video about it after all.

---

Now it's slightly more readable:
![](https://fabricate.hackclub-assets.com/7488840251176289550cef36801f0c761d6fb02939be9c7d4347704196911894/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9190c90d586f270a7ed2b88dd0373b2e07663c06634dd60a09857aa069b04170/image-png/image.png)

---

Well is seems to be mostly done, I do have to get a public repo up for this now probably, so that's next :)

**Total time spent: 4h 18m**

# December 14, 2026: Reroute and stupidity check
<!-- fabricate:entry 6345 -->

## Short little journal

I rerouted the whole PCB!
Before:
![](https://fabricate.hackclub-assets.com/165e8d15cfbe6ce217d6f03f47faa3f1412fb397093983fdccde1a3714875ccb/image-png/image.png)
After:
![](https://fabricate.hackclub-assets.com/f707e09d52e0f639c5120abefb889c45a5f42c52053df41deb5d1b1da8bed179/image-png/image.png)

The signal lines were a little messy so I got worried about EMI n Stuff, this should be better for that.

---

## More Ident
The keen eyes among you might notice that `JP1-6` and `JP1-7` are in fact the audio lines. I did add them because it was something I could quickly test. So I did a stupidity check and checked to see if they were connected to the audio lines. They were. So that's nice.

`JP1-4` is still unknown :(

Oh also made a git repo :)

**Total time spent: 2h 30m**

# December 26, 2026: Final things before ship
<!-- fabricate:entry 8007 -->

Here is some things I needed to get done before I could ship this
- Sanity Check
- FULL GIT REPO
- Updates to BOM
- Readme.md
- CAD files

## Sanity Check
First up I did a sanity check exporting my schematic as a PDF and sending it out on the slack for a few other people to check. They said it looked good so that passed. :)

---
## FULL GIT REPO
### Updates to the BOM and creation of readme
I went ahead and checked over my BOM to see if I was missing PCB parts and I don't seem to be :). I then went ahead and made my readme which is pretty simpile

![](https://fabricate.hackclub-assets.com/587bd446342033c9b061acb51591ae6c7d2cfe64539d6a80540375ddeb162cb1/image-png/image.png)

### CAD files 
Now all that I had left was the longest part: The creation of the board and stand in CAD

Now eagle (my PCB software) doesn't have a way to export the board as a step file. I mean it did, but the servers were taken offline so now it doesn't. :( I went ahead and looked for a site that could take Gerber files and make them into a 3d model and I found [pcbtools.eu](https://pcbtools.eu/tool/?go=1).

Now on my first run thru, I fed it the wrong Gerber file, and ended up spending quite some time fixing it up until I realized my mistake. Then I had to run it back with the correct Gerber file.

Although it turned out quite while in my opinion:
![](https://fabricate.hackclub-assets.com/8339e9cf08fc2ac5994619e2d6b4c1c5b9c2ed21937225774d3a56c9dd30562d/image-png/image.png)

---

Then I just had to make the stand which was pretty easy, just a box with some small little popups to wedge the board into (the same way it's held in the headset).

![](https://fabricate.hackclub-assets.com/86315d5f3cdbd30f16e22f0fad45c046b139d46c0b7069caaa0bf49210fa5f41/image-png/08dea350-30f7-4b70-9554-c28478eeaeb7.PNG)

---

Now it's ready to ship (hopefully) :3

**Total time spent: 2h 36m**
