# Journal Information
This project is a qualifying projuct for [Hack Club Uplink](https://uplink.hackclub.com/). I will be following their [tutorial]() for this project.

# Journal Entries
## December 19th, 2026 - 3 Hours
For this project, I'll be designing a tamagotchi. I'll be giving it a fried egg design, so the screen will be like the yolk and the case will be like the white.

![sketch](/assets/sketch_1.png)

Today, I want to finalize what components I will be using for this project and start the design of the PCB. 

### Parts Selection
The tutorial recommends these parts:

- XIAO-ESP32-C3
- 0.96" I2C OLED display
- Buttons (4.5mm, this guide uses 3)
- 12x9.5mm Piezo buzzer
- 3.7V LiPo battery

Although I like using the ESP32-C3 Super Mini better because the XIAO is so much more expensive, I think it can be justified this time for the built in battery charging.

Instead of a 0.96" OLED display, I want to use a 1.28" TFT Round Display because it can display a lot more colors. However, it uses a lot more GPIO, and I'm not sure if the XIAO has enough. I'll just start drawing the schematic and I'll deal with it somewhere else

### Schematic
Let's start drawing!

For the display, I'll have to make my own drawing, footprint, and 3D Model. I'll use this [listing](https://www.aliexpress.us/item/3256811856877476.html) for it's dimming pin and the 4 mounting holes.

## December 20th, 2026 - 6 hours

Today, I finished all of the screen stuff for KiCAD. It took a long time because this was my first time drawing on KiCAD

|Schematic                                 |Footprint                                 |3D Model                           |
|------------------------------------------|------------------------------------------|-----------------------------------|
|![screenshot](/assets/LCD_schematic_1.png)|![screenshot](/assets/LCD_footprint_1.png)|![screenshot](/assets/LCD_3D_1.png)|

Next, I need to pick out the buzzer. The tutorial recommends an active buzzer but I want to use a passive buzzer since you can have different tones instead of just one fixed one. 

I'm kind of worried im straying too far off the tutorial but I'm sure it's fine.

The schematic is already in KiCAD, so I just need to draw the footprint and 3D model

|Footprint                                    |3D Model                              |
|---------------------------------------------|--------------------------------------|
|![screenshot](/assets/buzzer_footprint_1.png)|![screenshot](/assets/buzzer_3D_1.png)|

I'm going to be honest, I'm only like 70% sure this PCB will work because this is my first time doing a lot of this stuff.

Okay, since we're all done with the footprints, symbols, and 3D Models, let's start drawing out where each pin will go. 

The XIAO ESP32 C3 has 14 pins. 3 of which are power pins. There are 2 pads on the bottom which are for the battery. This leaves me with 11 GPIO pins. The tutorial uses a lot less pins than I do since their display uses I2C, while mine uses SPI. According to my current schematic, I need 10 GPIO pins. 

I want to save power by not having the screen on all the time, so I'll make the buttons wake up the ESP32 when pressed. Pins 0-3 support this. I'll assign the buttons to pins 1, 2, and 3 because pin 0 is a boot pin.

Ideally, I'd be able to avoid the boot pins, but I can't because of the limited GPIO.

|XIAO Pins|Module Pins|Notes|
|---------|-----------|-----|
|D0       |Unused     |Boot |
|D1       |Button 1   |     |
|D2       |Button 2   |     |
|D3       |Button 3   |     |
|D4       |LCD RES    |     |
|D5       |LCD BLK    |     |
|D6       |LCD DC     |     |
|D7       |Buzzer     |     |
|D8       |LCD SCL    |Boot |
|D9       |LCD CS     |Boot |
|D10      |LCD SDA    |     |

![schematic](/assets/schematic_1.png)

## December 21st, 2026 - 2 hours
I've laid out all the parts. I would want it to be fairly symmetrical now it's time for routing!

Something unique I did for this PCB was place the buttons in a circle around the center of the screen

It took me a while but I finally finished routing. Unfortunately, I placed some components into weird spots so it made it harder to route efficiently.

|Top|Bottom|
|---|---|
|![PCB](/assets/PCB_isometric_1.png)|![PCB](/assets/PCB_isometric_2.png)|

I decided to mount the buzzer on the bottom to save space. I mounted the XIAO to the bottom for the battery placement. I plan to solder two wires to the battery pad and connect it to the battery which will lay underneath the case.

I used a copper pour for the ground to make it a bit easier to route all my components. 

Now that I look at the 3D model, I realize that the screen isnt centered on the PCB so now I have to reroute everything

![PCB](/assets/routed_1.png)

I added my silkscreen signature and I think I'm gonna be wrapping this up because it's 3AM the next day.

Tomorrow, I'll work on the CAD and hopefully submit. I also need to pick the battery, I almost forgot.

## December 22nd, 2026
Today, I got started on the CAD. I started by sketching out the imporant features that I will need to design around, specifically the screen.

![CAD](/assets/CAD_sketch_1.png)

I realized that doing a fried egg type of case would make it insanely bulky, so I'll be doing a boiled egg sliced in half.

I just realized that the USB port will be buried 3cm in from the edge of the case. I think I'll do a negative offset from my current sketch and import it into KiCAD, then we'll reroute.

![CAD](/assets/CAD_sketch_2.png)

I exported it as a DXF and imported it into KiCAD

![PCB](/assets/PCB_outline_1.png)

yes i love PCB design so much!!!

## December 23rd, 2026 - 1.5 hours
Okay, I finally rerouted everything. I also made all the routing look a lot better, which I'm pretty proud of.
![PCB](/assets/routed_2.png)

I got started on the CAD. I added a hole where the speaker will sit so that it will sound better
![CAD](/assets/case_1.png)

While modeling the holes, I found out that my footprint was designed a little off. 

It's getting kind of late, so I'll continue tomorrow.