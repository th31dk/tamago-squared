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

For the display, I'll have to make my own drawing, footprint, and 3D Model. I'll use this [screen](https://www.aliexpress.us/item/3256811856877476.html) for it's dimming pin and the 4 mounting holes.

## December 20th, 2026 - 3 hours

Today, I finished all of the screen stuff for KiCAD. It took a long time because this was my first time drawing on KiCAD

|Schematic|Footprint|3D Model|
|---|---|---|
|dsdsd|sdsdsd|![screenshot](/assets/LCD_3D_1.png)|

Next, I need to pick out the buzzer. The tutorial recommends an active buzzer but I want to use a passive buzzer since you can have different tones instead of just one fixed one. 

I'm kind of worried im straying too far off the tutorial but I'm sure it's fine.

The schematic is already in KiCAD, so I just need to draw the footprint and 3D model

