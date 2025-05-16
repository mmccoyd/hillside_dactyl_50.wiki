# Build: Shield rare jumpers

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

The more commonly needed jumpers for
    power, split data, and led data
are covered in the main shield build article.
