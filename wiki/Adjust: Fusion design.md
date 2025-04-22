# High level notes on Fusion design

## MCU Breakout Corner

- Walls, wall holes and mounts for Breakout

- Origin is at Dactyl lowest plane
- Joint PCB at
  - PCB: Bottom center of upper screw hole, as a handy reference.
  - Component: Origin
  - Distance: 3.6 mm up from origin plane
    - 1.6 for base plate
    - 2 for pins and slack (giving a a bit more for mid height sockets)
- Screw insert 1 at
  - origin
  - rotated z 180
  - up: 5.2 =  3.6 + 1.6
- Screw insert 2 at:
  - jointed to hole in PCB

## Thumb Cluster

- The thumbs with end guards and web. Ready to joint to the keywell sketch.
- Their diagram provides a joint origin that makes them:
  - 2° less tented
  - 2 mm higher than index column home row
- Meant to joint to the index column a half key down from the bottom.
- Bug: suppressing its outer lofts group unanchors the MCU corner
  and most walls just disappear.

## Walls

- define a construction plate for their base, and for the bottom plate

## Bottom Plate

- Origin is at wall origin
