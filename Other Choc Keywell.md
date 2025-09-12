There are fewer keywell boards for choc v1 than for MX,
    both prebuild or to build.

-   Choc-spaced
    -   Prebuilt
        -   [MoErgo Glove 80](https://www.moergo.com/)
            is the only I know of, and it looks nicely done.
    -   Pre-designed but hand-wire/assemble
        -   Hillside is the only I know of.
-   Choc or almost-choc spaced generator
    -   [Cosmos generator](https://ryanis.cool/cosmos/beta)
        is the easiest I know of, and it does have a build service.
        Configuring it for choc-spaced can raise body thickness warnings.
-   Not quite choc-spaced others include
    -   [Basilisk](https://github.com/radlinskii/basilisk)
    -   [YellowAfterLife's list](https://yal-tools.github.io/ergo-keyboards/?shape=Keywell&switchProfile=Choc)
        has a few more options.    


The Hillside Dactyl 50 has tight choc-spacing and I think a trimmer 
    and smoother body than a Cosmos generated board.

But the Cosmos is great tool
    because a roughly good fit is important in a keywell board
    and tastes differ.
With the Cosmos you can design the key positions most any way
    you want and it will build a body for you.
With the caveats about tight choc spacing and z differences.

## Cosmos settings for a roughly similar board

Below are setting for the Cosmos generator to be roughly similar to the
    Hillside Dactyl 50.
This is not an exact replica of the Hillside key locations,
    but it is in the same ballpark, other than the thumbs.

With the default height (z) changes between columns
    and the below choc-spaced settings,
    Cosmos will generate warnings of thin body sections.
Workarounds for that would be spacing the columns a little further
    apart horizontally or a little closer together vertically (z).

This is not the latest or the best way to configure Cosmos,
    just a way.
And a way that I've only played with and not printed.
Starting from their default setting.

-   Mode: Advanced
-   Display: 3D or thickness
-   Extra features: Turn off wrist rests (at page bottom)

-   Upper keys
    -   Add outer column, remove number
    -   Keycap, switch: choc, choc v1 direct solder
    -   Spacing 
        -   horz: 18  which can cause case thickness issues
        -   vert: 17  which seems to work fine
-   Curvature
    -   Row: 0, rotate: 0
    -   Leaving col: 15, tent: 12 as defaulted

-   Thumb
    -   Row curve: 15 (slight dish) or 10 (flat I think)
    -   Hor: 18.2
    -   Ver: 17

-   Edit cluster (thumb)
    -   x: -35.8
    -   y: -20.6
    -   z: - 7.6
    -   r x: -11.9
    -   r y:   5.8
    -   r z:  34.4
    -   Moving the row with two thumb keys to be an upper row 
        would match the Hillside better and smooth the outline, 
        but I've not played with that.

-   Case
    -   I would add wall shrouding of 7 mm or more
        but I'm just curious about the choc handling in the 
        keywell and thumb.

[Cosmos set as above](
https://ryanis.cool/cosmos/beta#cm:CqUBChESBRCQQSATEgIgABIAODFAAAoREgUQkE0gExICIAASADgdQAAKHhIFEJBZIBMSAiAAEgMQsC8SBRCwXyAoOAlAgPC8AgobEgUQkGUgExICIAASAxCwOxIFELBrICg4CkAAChUSBRCQcSATEgIgABIAOB5AgIaKwAcKGhIEEBAgExIGEKCACiAAEgIQMDgyQICGisAHGABA6IWgrvBVSNzwoqABCosBCisSExDAgAJAgICYAkjCmaCVkLwBUEMSEkCAgMwCSMKZoJWQvAFQhgFYOjgIChUSEBBAQICAIEjQlYDdkPUDUAtQngIKJxIQEEBAgID4AUjmmfynkAtQVxIRQICApANI8JnEtdAwUHRYlQFQfxgCIgsItgEQqgEYxgogAEDLi+yc8DJIrZGopMCTBhADGIYgIggItAEQqgEYADgDggECBAJoAA==
)
