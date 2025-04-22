# Tools and Parts

This is a high level roadmap and check off list of the tools and parts needed. 

For simplicity, it lists one option per part.
See [Parts Alternatives](./Parts Alternatives.md) for more options and some discussion.

## Tools

   | Tool                   | Type               | Num | Cost | Shop                     |
---| ---                    | ---                | ---:| ---: | ---                      |
 ✓ | Heat-Set insert for soldering iron | 4-40 / M3   |  1| \$10  | [Adafruit](https://www.adafruit.com/product/4239)|
 - | Alen keys for screw heads     |             |   |      | McKaster-Carr |
 ✓ | Flux pen                              | | 1 | \$8 | [AdaFruit](https://www.adafruit.com/product/3468)|
 ✓ | Soldering iron, solder, etc   |             |   |      | AdaFruit |
 - | Blue Tach Adhesive            |             |   | \$6  | [Amazon](https://www.amazon.com/Blu-Tack-S050Q-Reusable-Adhesive-75g/dp/B001FGLX72) | 

## Parts: Core Keyboard

The first column is for ✓ing things off once you have each item in hand, ordered, or defered.
The qualtity is *as installed*, a few spares are handy depending on the part. Costs are before tax and shipping.

### Dactyl Body

   | Part                  | Type                           | Num | Cost | Shop                       |
---| ---                   | ---                            | ---:| ---: | ---                        |
n  | Upper                 | 3D print (Nylon SLS)           |   2 | \$44 | [JLC 3DP](https://jlc3dp.com/3d-printing-quote) |
n  | Bottom plate          | 3D print (Nylon SLS)           |   2 | \$16 | [JLC 3DP](https://jlc3dp.com/3d-printing-quote) or SendCutSend (metals) |
n  | (Wiring frame thumbs) | 3D print (Nylon SLS)           |  (2)| (\$6)| [JLC 3DP](https://jlc3dp.com/3d-printing-quote) |
n  | (Wiring frame keywell)| 3D print (Nylon SLS)           |  (2)| (\$16)| [JLC 3DP](https://jlc3dp.com/3d-printing-quote) |
✓  | Heat-Set Inserts      | M3 x 4mm                       | ~20 |  \$6 / 50| [Adafruit](https://www.adafruit.com/product/4255), [McMaster Carr](https://www.mcmaster.com/94459A130/), [DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4255/10244656) |
L  | Screws M3 for bottom           | M3 x 6mm, flat head standard countersink  | ~20 |  \$6 | [McMaster Carr 18-8 SS hex head works](https://www.mcmaster.com/products/screws/fastener-head-type~flat/flat-head-profile~standard/drive-style~hex/material~stainless-steel-2/material~18-8-stainless-steel/thread-size~m3/?s=m3+screws)  |
L  | Screws M3 for breakout          | M3 x 6mm, button head (or the countersink)   | 4 |  \$2 | McMaster Carr  |
L  | Screws M1.6 for display          | M1.6 x mm, button head (or the countersink)   | 4 |  \$2 | McMaster Carr  |

### Key Matrix

   | Part                 | Type                     | Num | Cost | Shop     |
---| ---                  | ---                      | ---:| ---: | ---      |
n  | Amoeba Choc 14       | PCB 1.2 mm w/ PCBA diode |  50 | \$22 | [JLC Fab & PCBA for 120](https://cart.jlcpcb.com/quote) |
n  | Mill-Max key sockets | 7305-0-15-15-47-27-10-0  | 100 | \$27 | [Mouser](https://www.mouser.com/ProductDetail/Mill-Max/7305-0-15-15-47-27-10-0?qs=QVz7UnnaAAGZJgZDI7Hd%2FA%3D%3D), [DigiKey](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/7305-0-15-15-47-27-10-0/1765737) |
✓  | Wire                    | Silicone 30 AGW stranded | ~4m |  \$2 | [Adafruit](https://www.adafruit.com/product/2051)  |

### MCU with Breakout PCB

   | Part               | Type            | Num | Cost | Shop            |
---| ---                | ---             | ---:| ---: | ---             |
n  | Breakout board     | PCB 1.6 mm with PCBA   |   2 | \$30 ish  | [JLC Fab & PCBA for 5 pairs](https://cart.jlcpcb.com/quote) |
✓  | MCU                | Nice!Nano       |   2 | \$50 | [LittleKeyboards](https://www.littlekeyboards.com/collections/mcus/products/nice-nano), [NiceKeyboards](https://nicekeyboards.com/nice-nano/#find-a-store) |
✓  | MCU sockets        | high or low     |   4 |      | DigiKey         |
✓  | Reset switch       | side press      |   2 |      | DigiKey         |

### Battery or Split
   | Part            | Type                     | Num | Cost | Shop    |
---| ---             | ---                      | ---:| ---: | ---     |
✓  | Battery         | JST-PH plug 2-pin, ~400 mAh     |   2 | \$14 | [Adafruit](https://www.adafruit.com/category/574)  |
✓  | Connector header | JST-PH 2-pin                    |   2 | \$2  | [DigiKey](https://www.digikey.com/en/products/detail/jst-sales-america-inc/S2B-PH-K-S/926626) |
✓  | On/off switch   | side                     |   2 |      | DigiKey |
-  | Extension cable | JST-PH 2-pin, 100 mm     |   2 |  \$4 |   ??    |

   | Part            | Type                     | Num | Cost | Shop    |
---| ---             | ---                      | ---:| ---: | ---     |
✓  | USB-C cable for split| USB 2.0 is fine        |  1  |  \$5   | [Sparkfun USB 2.0 3'](https://www.sparkfun.com/products/16905)        |

### Switches and Keycaps
   | Part          | Type                     | Num | Cost | Shop               |
---| ---           | ---                      | ---:| ---: | ---                |
✓  | Switches      | Choc v1                  | 50  | \$25 - \$45 |  [Lowprokb](https://lowprokb.ca/products/ambients-silent-choc-switches) |
?  | Keycaps       | Choc v1                  | 50  | \$20 - \$50 |  [MoErgo](https://www.moergo.com/collections/moergo-keycap-collection), [SplitKB](https://splitkb.com/collections/switches-and-keycaps?filter.p.m.my_fields.switch_compatibility=Kailh+Choc), [Lowprokb](https://lowprokb.ca/collections/keycaps), [Asymplex](https://www.asymplex.xyz/product/cs-chicago-stenographer-profile)        |

## Parts: Optional

### Bump-ons and Tenting

   | Part                     | Type              | Num | Cost | Shop            |
---| ---                      | ---               | ---:| ---: | ---             |
✓  | Bump-ons                 |                   | ~20 |      | Amazon          |
n  | small magnets for base   |                   | ~20 |      | Amazon / McMaster  |
L  | Metal plate or ring      |                   |   2 | \$10 | Amazon          |
L  | Phone magnetic mount     | to 1/4"           |   2 |      | Amazon          |
L  | Tripod or base           | Z- camera mount   |   2 |      |                 |
   | (Nut inside base plate)  | (1/4" for tripod) | (2) |      | (McMaster Carr) |

### LEDs

   | Part            | Type                     | Num | Cost | Shops   |
---| ---             | ---                      | ---:| ---: | ---     |
✓  | LEDs            | SK6812-MINI-E            |   4 |      | DigiKey, Adafruit |
✓  | On/off switch   | side                     |   2 |      | DigiKey |

### Display

   | Part            | Type                     | Num | Cost | Shop            |
---| ---             | ---                      | ---:| ---: | ---             |
✓  | Display         | Nice!View w/ header      |   2 | \$40 | [NiceKeyboards](https://nicekeyboards.com/nice-view#find-a-store) |
✓  | Jumper cable    | 5-pin, 0.1" pitch, 6-8"  |   2 |      | [Adafruit](https://www.adafruit.com/product/4937)   |
L  | vic cable and PCB hearder |


### Key Matrix extra security
   | Part            | Type                     | Num | Cost | Shop            |
---| ---             | ---                      | ---:| ---: | ---             |
n  | Screws M1.6 x 5 mm | standard              | 50 | \$16| [McMaster Carr] |
n  | Screws M1.6 x 5 mm | Self thread for plastic  | 50 | \$16| [McMaster Carr](https://www.mcmaster.com/96817A401/) |
