# Parts: Keycaps

This is my plan for keycaps using the sculpted Asymplex Chicago Steno.
The Asymplex add a little more curve to the keywell, which seems nice.
Plus I like the subtle dish center within the cylindrical shape.

Some other options include:

-   [MoErgo MCC](https://www.moergo.com/collections/moergo-keycap-collection)
    -   Around $25 for all blanks, $50 for labeled.
    -   These are good for the columns, but convex are better on the thumbs.
-   MBK
    -   Around $25.
-   3D printed keycaps.

## Profile and color plan

The colors match the default keymap as that simplifies explaining the board to others,
  and mine is still evolving.

Colors: Core - Beige, Layer - Light Blue, Mod - Deep Blue, Outer - Gray.

-   Core: Standard (Beige)
-   Homing: (Beige) Index and inner pinkie
-   Outer: Standard (Gray)
-   Utility: Slanted (Gray)
-   Thumbs :
    -   Upper: ergo ergo    (or ergo convex)
    -   Lower: ergo convex ergo
    -   Colors for each could be most any of Beige, Light Blue, Blue, or Gray

This maintains the existing Hillside color scheme, which I still like.

Utility row: A slanted utility seems the best compromise.
As it is best to keep all the core keys the standard dish profile.
A profile jump is inevitable, absent using all flat or a custom profile.

Outer column: Standard, but should also experiment with the cording variety.

## Order tally

Organized by board area.
Each line lists:
board area, part name, color, count, note or use, (extras).

```csv
Core, 30% kit, Beige, 1, (extras: two flat Beige, due to extra homing)
Homing, Homing, Beige, 1, giving us four total homing

Outer, Column, Gray, 1, ,
Utility, Column, Gray, 1, , (extra: two flat Gray)

ThU-Home, Convex, Sky Blue, 1, mod, , upper thumb flat experiment
Outer, Cord column, Gray, 1, , pinkie cording experiment
Spare, Column, Beige, 1



ThL-Reach, Ergo, Light Blue, 1, layer
ThL-Home, Convex, Beige, 1, space, (extra: one convex white)
ThL-Home, Convex, Sky Blue, 1, shift, (extra: one convex blue)
ThL-Tuck, Ergo, Gray, 1, util, (extra: one ergo gray)
ThL-Tuck, rgo, Sky Blue, 1, mod, (extra: one ergo blue)

ThU-Reach, Ergo, Gray, 1, util
ThU-Home, Ergo, Sky Blue, 1, mod

```

Tally is for the complete keyboard.
Items ordered are sold and counted as L/R pairs.
Extras left over are counted as individual keys.

## Experiments with extras from above

-   Utility row as flat gray
    -   Experiment with the R3 replaced by homing or unused from the utility row.
    -   Thou two of them are Beige.
    -   Would need two gray column kits to do both sides as gray.

## Later options

Blue shift keys in the outer columns could be nice,
    but two thirds of the blue column set would be unused with just one board.
It's something to look at later.

Homing keys in a different color, maybe wine red.

## Order list

```csv

ThU-Home, Ergo, Sky Blue, 1, mod
ThL-Tuck, Ergo, Sky Blue, 1, mod, (extra: one ergo blue)
ThL-Tuck, Ergo, Gray, 1, util, (extra: one ergo gray)
ThU-Reach, Ergo, Gray, 1, util
ThL-Reach, Ergo, Light Blue, 1, layer

ThL-Home, Convex, Beige, 1, space, (extra: one convex white)
ThL-Home, Convex, Sky Blue, 1, shift, (extra: one convex blue)
```

To create an order list grouped by part name and color,

-   Copy the order list to this section
-   Reorder the fields as: part name, color, count, board area.
    -   `:'<,'>!gawk --csv '{print $2, $3, $4, "\t", $1}' `
-   Group by part name and color.
    -   `:'<,'>sort`

## Asymplex color names

-   Core: Beige (Beige)
-   Layer: Light Blue (Cyano Blue)
-   Mod: Deep Blue (Sky Blue)
-   Outer: Gray (Gray)

## Costs

About $250.

-   30% kit, $113
-   Homing, $8
-   Column, $23
-   Cording, $23
-   Ergo, $8
-   Convex, $8

## Asymplex links

-   [Columns](https://www.asymplex.xyz/product/cs-chicago-stenographer-profile)
-   [Ergo Thumb](https://www.asymplex.xyz/product/cs-ergo-sets)
-   [Convex Thumb](https://www.asymplex.xyz/product/chicagosteno-convex-caps)
