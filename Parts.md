These are the parts I used.
But see also
    [Parts: Alternatives](Parts:%20Alternatives) and
    [Parts: Alternatives - wire](Parts:%20Alternatives%20-%20wire).

The first column is for ✓ing off when a part is in hand, ordered, or deferred.
The quantity is __as installed__, a few spares are handy. Costs are before tax and shipping.

## Core


### Body

|   | Part                  | Type                           | Num | Cost | Shop                   |
|---| ---                   | ---                            | ---:| ---: | ---                    |
|   | Body              | 3D print (Resin or Nylon SLS)  |   2 | \$14 - \$40 | [JLC-3DP]       |
|   | Bottom            | 3D print (Nylon SLS)           |   2 | \$14 | [JLC-3DP] |
|   | Heat-set insert   | M3 x 4mm                       | 14 |  \$6 / 50| [Adafruit][Adafruit_screw_inset], [McMaster Carr][McMaster Carr_screw_inset], [DigiKey][DigiKey_screw_inset]  |
|   | Screw - shield    | M3 x 6mm, button head                      | 4 |  \$6 / 100 | [McMaster Carr 18-8][McMaster-screwbutton]  |
|   | Screw - bottom    | M3 x 6mm, countersink flat head standard   | 12 |  \$6 |  [McMaster Carr 18-8][McMaster-screwflat] |

[JLC-3DP]: https://jlc3dp.com/3d-printing-quote
[Adafruit_screw_inset]: https://www.adafruit.com/product/4255
[McMaster Carr_screw_inset]: https://www.mcmaster.com/94459A130/
[DigiKey_screw_inset]: https://www.digikey.com/en/products/detail/adafruit-industries-llc/4255/10244656
[McMaster-screwflat]: https://www.mcmaster.com/92125A126/
[McMaster-screwbutton]: https://www.mcmaster.com/92095A179/


### Key Matrix

|   | Part           | Type                     | Num | Cost | Shop     |
|---| ---            | ---                      | ---:| ---: | ---      |
|   | Amoeba         | Choc 14 PCB 1.2 mm w/ PCBA         |  50 | \$22 / 120 | [JLC-PCB]|
|   | Socket         | Mill-Max  7305-0-15-15-47-27-10-0  | 100 | \$33 | [Mouser][Mouser-millmax], [DigiKey][DigiKey-millmax] |
|   | Wire single    | 30 AGW silicone stranded, between amoeba   | ~4m |  \$5 | [Adafruit][Adafruit-wiresilicone]  |
|   | Wire ribbon    | 30 AGW silicone stranded, to shield        | ~4m |  \$5 | [Adafruit][Adafruit-ribbonsilicone] |

[Mouser-millmax]: https://www.mouser.com/ProductDetail/Mill-Max/7305-0-15-15-47-27-10-0?qs=QVz7UnnaAAGZJgZDI7Hd%2FA%3D%3D
[DigiKey-millmax]: https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/7305-0-15-15-47-27-10-0/1765737
[Adafruit-wiresilicone]: https://www.adafruit.com/product/2003
[Adafruit-ribbonsilicone]: https://www.adafruit.com/product/3889


### Shield and MCU

The [shield wiki](https://github.com/mmccoyd/hillside_dactyl_shield/wiki)
    provides more details.

|   | Part               | Type                  | Num | Cost | Shop            |
|---| ---                | ---                   | ---:| ---: | ---             |
|   | Shield             | PCB 1.6 mm with PCBA  |   2 | \$30 / 5 pair | [JLC-PCB]|
|   | MCU Socket         | Mill-Max *ultra low* 315-43-112-41-003000    |   4 |  \$10   | [DigiKey][DigiKey-socketrow]        |
|   | Socket Pins        | Mill-Max 3320-0-00-15-00-00-03-0 |  48 |  \$5  | [DigiKey][DigiKey-pins]
|   | MCU                | Nice!Nano wireless    |   2 | \$50 |  [Nice!nano] |
|   | Reset switch       | APEM MJTP1117         |   2 | \$2     | [DigiKey][reset-switch]         |

[JLC-PCB]: https://cart.jlcpcb.com/quote
[DigiKey-socketrow]: https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/315-43-112-41-003000/4455232
[DigiKey-pins]: https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/3320-0-00-15-00-00-03-0/4147392
[Nice!nano]: https://nicekeyboards.com/nice-nano
[LittleKeyboards-mcu]: https://www.littlekeyboards.com/collections/mcus/products/nice-nano
[NiceKeyboards-mcu]: https://nicekeyboards.com/nice-nano/#find-a-store
[reset-switch]: https://www.digikey.com/en/products/detail/apem-inc/MJTP1117/1795496?gclsrc=aw.ds


### Battery
|   | Part            | Type                        | Num | Cost | Shop    |
|---| ---             | ---                         | ---:| ---: | ---     |
|   | On/off switch   | C&K JS Series JS202011AQN   |   2 |  \$2    | [DigiKey][onoff-switch] |
|   | JST Jack        | JST-PH 2-pin horizontal     |   2 | \$1  | [DigiKey][DigiKey-jst] |
|   | Battery         | JST-PH plug 2-pin, ~250 mAh |   2 | \$14 | [Adafruit][Adafruit-bat]  |
|   | Velcro strips   | stick on                    | ~3" | \$5  |         |

[Adafruit-bat]: https://www.adafruit.com/category/574
[DigiKey-jst]: https://www.digikey.com/en/products/detail/jst-sales-america-inc/S2B-PH-K-S/926626
[onoff-switch]: https://www.digikey.com/en/products/detail/c-k/JS202011AQN/1640096?gclsrc=aw.ds

### Switches and Keycaps
|   | Part          | Type             | Num | Cost | Shop               |
|---| ---           | ---              | ---:| ---: | ---                |
|   | Key switch    | Choc v1          | 50  | \$25 - \$45 |  [Lowprokb] |
|   | Keycap        | Choc v1          | 50  | \$20 - \$50 |  [MoErgo][MoErgo-cap], [SplitKB][SplitKB-cap], [Lowprokb][Lowprokb-cap], [Asymplex][Asymplex-cap] |

[Lowprokb]: https://lowprokb.ca/products/ambients-silent-choc-switches
[MoErgo-cap]: https://www.moergo.com/collections/moergo-keycap-collection
[SplitKB-cap]: https://splitkb.com/collections/switches-and-keycaps?filter.p.m.my_fields.switch_compatibility=Kailh+Choc
[Lowprokb-cap]: https://lowprokb.ca/collections/keycaps
[Asymplex-cap]: https://www.asymplex.xyz/product/cs-chicago-stenographer-profile


## Optional


### Building aids

|   | Part                      | Type              | Num | Cost | Shop      |
|---| ---                       | ---               | ---:| ---: | ---       |
|   | Wiring frame - keywell    | 3D print (Resin)  |   2 |  \$6 | [JLC-3DP] |
|   | Wiring frame - thumb      | 3D print (Resin)  |   2 |  \$2 | [JLC-3DP] |


### LED

|   | Part            | Type                     | Num | Cost      | Shops   |
|---| ---             | ---                      | ---:| ---:      | ---     |
|   | On/off switch   | C&K JS Series JS202011AQN|   2 | \$2          |[DigiKey][onoff-switch] |
|   | LED bare        | 5 mm diffused red        |   2 | \$4 / 25  | [Adafruit](https://www.adafruit.com/product/299) |
|   | LED smart       | SK6812-MINI-E            |   4 |  \$3 / 10 | [Digi-Key](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4960/14302512), [Keebio](https://keeb.io/collections/diy-parts/products/sk-6812-mini-e-rgb-leds-12-pack), [Adafruit](https://www.adafruit.com/product/4960), [KeyHive](https://keyhive.xyz/shop/rgb-leds) |


### Display

|   | Part            | Type                     | Num | Cost | Shop            |
|---| ---             | ---                      | ---:| ---: | ---             |
|   | Display         | Nice!View                |   2 | \$40 | [NiceKeyboards](https://nicekeyboards.com/nice-view#find-a-store) |
|   | Holding washer  | custom (or hot glue)     |   2 |  \$2 | [SendCutSend]      |
|   | Screw           | M2 x 4 button head       |   2 |  \$2 | [McMaster Carr 18-8][display-screw]  |
|   | Ribbon 5-wire   | 30 AGW silicone stranded | ~30 cm |  \$5 | [Adafruit][ribbon-wire]  |

[display-screw]: https://www.mcmaster.com/92095A451/
[ribbon-wire]: https://www.adafruit.com/product/3890

### Bump-ons, Tenting, or Back-hook

|   | Part                       | Type              | Num | Cost | Shop            |
|---| ---                        | ---               | ---:| ---: | ---             |
|   | Stand: phone ring or plate | Steel             |  2  | \$40 | [SendCutSend]     |
|   | Stand: glue                | super glue works  |     | \$5  |                |
|   | Stand: angled magnetic     | Phone UGREEN      |  2  | \$46 | [Amazon UGREEN]   |
|   | Back-hook: body            | 3D print (Nylon SLS) |  2| \$3 | [JLC-3DP]       |
|   | Back-hook: magnet          | 6 mm x 3 mm       |  8  | \$10 | McMaster        |
|   | Bump-on                    | Dragon scales     | ~20 |      | Amazon          |

[SendCutSend]: https://sendcutsend.com
[Amazon UGREEN]: https://www.amazon.com/UGREEN-Foldable-Phone-Stand-Holder/dp/B0C22V8WSF
