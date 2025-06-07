# Build: Shield

![Shield core](./image/build/s4_shield_core.png)

It is best to add the small parts to the shield
    before adding a nest of wires above it.
Adding  these components is fairly standard for any keyboard.
So for a detailed walk through on soldering the MCU and smart LEDs,
    see the build guide for the flat Hillsides.

A separate later step is wiring the key matrix and display to the shield.

## What gets done in the step

What you need to do depend on your final board needs.

-   MCU sockets
-   Jumpers on back (For *one* power source and optionally one LED type)
-   Reset switch
-   Battery power switch and JST jack
-   LED power switch
-   Smart LED(s) if using them
-   (Leave bare LED until later when fitting into the body, if using it)

<pic shield and parts>

## Solder jumpers on back

Jumpers for split power and LED choice must be soldered closed on the back.

### Split: Wireless or wired

Connect *one* and only one power source, plus split data if wired.

Wireless split

-   Solder the pads labeled "Power Bat 3.7v".

Wired split

-   Solder the pads labeled "Power split 5v".
-   Solder the pads labeled "Split data".

### LED data: Bare or smart

Bare LED

-   Data: Solder the bare side on the LED data two way jumper

Smart LEDs

-   Data: Solder the smart side on the LED data two way jumper
-   Power: Solder the RGB and RGB2.

## Solder components

<pic shield with most parts on>


## Rare jumpers

The shield has some extra jumpers that most people shouldn't need to change.

-   Vic bypass:
    This can be closed to direct LED data directly
    to the Vic connector if no smart LEDs are on
    the shield directly.
-   Case GND:
    This could be cut to isolate the case from the USB jack.
    Though the USB standard calls for them to be connected.
-   SCK term:
    The SCK term jumper, on the front, could be cut and bridged
    with a resistor if needed for clock timing, which should be unlikely.
