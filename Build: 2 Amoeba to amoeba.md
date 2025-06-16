<img src="./image/build/s1_wire_in_panel.png" width=40%>

You can do much of the matrix wiring with the amoeba
  still in the panel.
Doing it in the panel is easier,
  but the more of the between-column wires that you do there,
  the more deliberate you need to be while breaking them out of the panel
  to not tear those apart.
Using separate colors for row and column wires is nice.

## Cut wires to length

Cut and strip some tiny wires.
Longer is rarely bad, but these try to stay reasonably trim.

### Columns

-   14 wires
-   25 mm (before stripping each end 5 mm)
-   A 5 mm stripped end makes it easy for the wire to stay in the
    hole at an angle before getting it soldered.

### Rows

Note: These wire lengths are likely right, but check.
They have evolved over time.

For main area (before stripping each end 5 mm):

| P |    | P |    | R |    | M |    | I |    | I |
|:-:|:-: |:-:|:-: |:-:|:-: |:-:|:-: |:-:|:-: |:-:|
|   | 25 |   | 30 |   | 30 |   | 30 |   | 25 |   |
|   | 25 |   |*50*|   | 25 |   | 30 |   | 25 |   |
|   | 25 |   | 30 |   | 25 |   | 30 |   | 25 |   |
|   |    |   |    |   | 25 |   |    |   |    |   |

For thumb row (before stripping each end 5 mm):

|tuck|    |center|    |reach|
|:--:|:-: | :-:  |:-: | :-: |
|    |    |      | 25 |     |
|    |    |      |    | 30+ |
|    | 30 |      | 25 |     |

## Wire columns

The goal is for the wire ends to stick out past the PCB slightly after soldering,
    so that they can be cleanly clipped off.
And to have some slack in the final routed length.
You are going to be pressing down on these and other wires during assembly,
  so soldering them flat is likely best.
I lay the board with diode side down propped between two strips of rubber;
    that creates space below it for the wire ends.

For each wire:

-   Twist each wire end.
-   Bend into a U.
-   Insert one end into each hole.
    -   That should be possible with one grip on the U's center.
-   Hold one end down and flat, solder.
    -   The 5 mm end should keep it in the hole.
    -   It should be possible to have the iron heat the hole and wire,
        and sneak the solder in from the side.
    -   Or worst case, soak the wire is a liquid solder filled hole.
-   Repeat with the other end.

Once they're all looking good,

-   *Carefully*, without shearing off a diode,
    snip the protruding wire ends roughly flush with the amoeba top.
    Ideally you want them no higher than the Mil-Max lip.
-   Check for any wire strands that could cause shorts.

Soldering the columns in the keywell frame is not advised as
    the column pads touch the plastic of the keywell.

## Wire rows

You could do the columns various ways

-   Mostly or all in the panel, with longish wires with their ends crammed
    close together.
    Doing the end columns this way makes sense as the panel has almost the
    same distance as the keywell and the panel will keep the amoebas in one
    place.
    Or partly that and then....
-   Laid out on a work mat or by suspending the active amoeba with a third hand.
    Or....
-   Laying them in the keywell wiring aid and being careful to not melt the
    plastic.

The first and second are the safest, but messy in their own ways.
The last means the wire's final routing is there while soldering,
    but the amoeba can lift out of their sockets.

### In the panel

-   Wire the end index-index and pinkie-pinkie columns as they have a simple
    routing that the panel is set up for.
-   Before doing the middle, it helps to mark the top of each column
    with a letter: `I, I, M, R, P, P`.
-   For the middle
    -   One way is to just solder one end of each wire.
        The other end can be done when we have their expected orientations.
    -   Or you could use the keywell (or it wiring aid) to judge the direction
        each wire needs to go, and solder that while still in the panel.
-   Add the two short side-to-side thumb row wires as well.
-   Trim down any wires sticking through the amoebas
    so they don't interfere with the switch amoeba distance.
    Doing this in the panel is easier that later.
-   Cleanup: It's much easier to clean up the flux residue before splitting out
    of the panel.

### Break apart panel

Working in phases, break apart the panel

-   Break the center split between the middle and ring columns
-   Break the panel side rails off
-   For each half panel
    -   Break the panel top rail off (but not the bottom),
        one mouse-bite at a time.
    -   Break the three top amoeba from their connecting tab.
        -   Work at a table edge, pressing down on the next amoeba and use fingers to
            lift up the current amoeba just enough to break the mouse-bite grip
        -   angle the amoebas up slightly
        -   reach under them with pliers and break off each connecting tab.
    -   Repeat down the columns.
    -   At the table edge, use pliers to break off the panel bottom rail.
-   Test for connectivity and diode function.
-   Refresh the top of column labels if you would like.

### Test fit of amoebas in keywell and thumb

-   Possibly trim any really long wires
-   Fix any you put in the wrong place
-   Don't press the wires down hard in place yet

### Finish the half done row wires


<img src="./image/build/s2_wire_in_frame.png" width=40%>

I've done these from the bottom/wire side,
    as flipping the over to do from the tail side is too much work.


## Test

Continuity

-   Each column from top to bottom
-   Each row corrected segment from one end to the other

Diode

-   Each amoeba passes current from the outside switch contact,
through the diode, and to the row pad.


## Cleanup

Trim off the ends sticking through to the switch sides of the amoebas.
