# voice-controlled-pc-power-esp32

This is documentation and code for a project I built to turn my PC on and off using my voice (or the Alexa app). It uses an Echo Dot, an ESP32 and a relay module wired across the PC case power button.

![The finished build on my desk](20261210_144320326_iOS.jpg)

## Wiring diagram

![Wiring diagram](wiring-diagram.drawio.png)

## Why I built it

I wanted a way to control my PC's on/off state when I'm away from home, as I sometimes leave the house and forget to turn it off. My PC has a 1200W PSU and uses quite a lot of electricity.

I first thought about using a smart plug, but that seemed a bit boring. I'm already familiar with Arduinos and microcontrollers, so I decided to use a relay module instead. It means I can turn the PC on or off by voice, or from the Alexa app when I'm not near it. It also adds the ability to make a smart home dashboard in the future, instead of depending on a smart plug software/app.

## Parts list

- 1x ESP32 dev board
- 1x 5V relay module (with screw terminals)
- 3x jumper wires (ESP32 to relay)
- 2x extra jumper wires or short copper wires (relay to the power-button wires)
- Soldering iron and solder
- Heat shrink and/or electrical tape
- Wire strippers and cutters
- Multimeter (for finding the right wires and testing joints)
- USB cable and a 5V wall charger to power the ESP32
- An Echo Dot (or any Alexa device)

## How it works

The ESP32 connects to Wi-Fi and shows up in the Alexa app as a device called "PC", using the Espalexa library. When I say "Alexa, turn PC on", the ESP32 switches the relay for about 300 ms. The relay is wired across the case power button, so the PC sees it as a normal button press.

## Build steps

### 1. Find the front panel connector

Open the PC and find the front panel connector. On my board it's labelled `F_PANEL`. It's a 2x5 Dupont-style plug (9 holes, one blocked as a key). As I built this PC myself, this was easy.

![The F_PANEL connector](20261210_105648665_iOS.jpg)

### 2. Work out which wires are the power switch

Layouts differ between cases, so don't just copy mine. I used the multimeter to find out which wires are the power button:

1. Set the multimeter to **diode mode**. (My cheap multimeter doesn't beep in continuity mode, so I read the screen instead.)
2. A reading of **"1"** means no connection. A reading **close to 0** means the two wires are connected.
3. Put one probe on each of two wires, then **hold the case power button down** with the plug disconnected from the motherboard.
4. The pair that goes from "1" to near 0 only while the button is held is the power switch.

On my Hyte Y70 plug the top row of 5 holes is empty and the bottom row has 4 wires. I numbered the holes 1 to 5 along the top and 6 to 9 along the bottom. **Holes 8 and 9 are the power switch.** Holes 6 and 7 are the power LED, so I left those alone. (Be careful when testing: probing neighbouring holes can give false readings, as I found out.)

### 3. Splice into the power switch wires

1. Cut each of the two power switch wires (holes 8 and 9) in half.
2. Strip both ends of each cut wire.
3. Strip both ends of two extra jumper/copper wires.
4. For each wire, twist the two cut ends and one jumper wire together, so three bare wires are joined, then solder them.
5. Cover each joint with heat shrink or electrical tape.
6. Repeat for the other wire.

![A soldered joint before insulating](20261210_130417919_iOS.jpg)

### 4. Test the joints

I tested each joint with the multimeter by putting one probe on the pin hole and the other on the end of the new jumper wire. My first joint didn't work, because the wires weren't twisted together well enough, so I twisted them more and re-soldered. It's worth testing before you put everything back together.

### 5. Connect the relay

Put the two jumper wires into the relay's screw terminals: one in **COM** (the middle screw) and one in **NO** (normally open). It doesn't matter which wire goes to which screw, as the power button has no polarity. My screws weren't labelled, so I worked out which was NO by testing with an LED on a breadboard first.

### 6. Connect the ESP32 to the relay

| ESP32 | Relay |
| --- | --- |
| D26 | S (signal) |
| VIN | + |
| GND | - |

Power the ESP32 from a **wall USB charger, not the PC**, so it stays on when the PC is off.

### 7. Upload the code

1. Install the **Espalexa** library in the Arduino IDE.
2. Upload the sketch to the ESP32.

### 8. Add it to Alexa

In the Alexa app, run **Discover devices**. A new device appear, i named it PC... for obvious reasons.

### 9. Test it

I plugged the PC in and said "Alexa, turn PC on". It worked first time.

## Things to know

- **No feedback.** The ESP32 can't tell whether the PC is actually on, so Alexa's on/off state can be wrong.
- **On and off do the same thing.** Both send a power-button press. For "turn off" to work, set Windows to shut down when the power button is pressed (Power Options).
- **Layouts differ.** Another case or motherboard will have different pins, so test with a multimeter and don't assume.

## Safety

This only touches the low-voltage power-switch wires on the motherboard header. Do it at your own risk and keep the PC unplugged while cutting and soldering.

## Future ideas

- Voice control for my lights
- Home Assistant integration
- A custom "Jarvis" wake phrase
- A way to read whether the PC is really on
