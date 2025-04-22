# Height changes of base to keywell

## Places based on distance to bottom plate

How the keywell height affects each assembly in order of impact

- User parameter height_delta is positive if keywell was raised more
  above the base plate.

- Walls
  - The walls define a construction plane 'lowest plane' for their base.
    - It is at - 26 - height_delta mm
    - The Bottom Plate using it as well.

- Keywell jointed to walls origin so should stay with that wall top
  - pinky edge needs to go down though
    - modified the sketch

- No effect:
  - Bottom Plate - as it uses the wall's lowest plane for its sketch.
  - Screw insert - as it's an isolated assembly.
  - MCU Corner - as walls grow/shrink above it.
  - Display - as it's jointed to a keywell keycap, so it stays with keywell
  - Thumb cluster - as it's jointed to keywell

## Base thickness affects

- MCU corner
  - walls 10 12 etc mm up
  - joints: all align offset z
  - extrude walls up 17 mm
  - joints to bottom inserts : 1.7 to 3.1 mm
  - joint to MCU up 2 mm
  - sketch elements up 2 mm except base stop goes 1.7 to 3.1
- Walls
  - screw inserts 1.7 to 3.1
