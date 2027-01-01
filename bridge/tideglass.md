# Tideglass and the stripes inside a shadow

A glass ball casts a dark oval on a submerged dial. Inside it a white patch of concentrated light bends as the water moves. Which colored lines belong to the water?

[Hold the room still](hold-the-room.md) used a fixed landmark to test a moving surface. Here the dial stays rigid and its image should bend. Freeze the scene and change only the way light lands on the floor. A stripe that changes with the sampling grid deserves suspicion.

## Try four renders

Use a sphere of radius 0.86 centered 0.94 units above mean water, with a flat receiver 0.62 below. Aim parallel rays slightly off vertical toward the pool. Trace entry and exit at the sphere, then refract through a rippled surface with air-to-water ratio 0.7502. Start with concentric waves of amplitude 0.01 and wavelength 0.35. Keep the water, viewpoint, lighting and exposure identical in all four takes.

Launch 2048 squared rays on an 11 unit square. For rays hitting the sphere, assign red, green and blue in turn using the remainder of column plus row divided by three. Use illustrative indices 1.377, 1.391 and 1.405. Accumulate hits additively into a 2048 square floating-point map with a five pixel Gaussian footprint. Build mip levels after summing. Use trilinear sampling.

1. Use cell centers and read level zero.
2. Displace each center by a repeatable random offset up to 0.475 cell per axis. Stay at level zero.
3. Return to centers and read level 1.6, blending levels one and two.
4. Combine the offsets and level 1.6.

## What changed

In our 1920 by 1080 still at 3.15 seconds, halfway between zero-based frames 94 and 95 at 30 fps, regular colored bands crossed the dark side of the focal patch. Offsets alone broke them into speckles. Filtering the light map softened both patterns while the luminous fork remained visible.

| Take | Color variation | Bright pixels |
| --- | ---: | ---: |
| Centers | 3.61 | 3576 |
| Offsets | 3.79 | 3593 |
| Filter | 1.72 | 3609 |
| Both | 1.70 | 3614 |

Use 8-bit display RGB converted to signed floats. At (990,739) from top left, take an 80 by 50 patch. Subtract blue from red at each pixel, then average absolute differences between horizontal neighbors. Count green values above 225 in the surrounding 480 by 320 crop starting at (720,624). Reposition these boxes for your own shot.

The count guards against losing the bright patch wholesale. It says little about the shape of its tips. The small difference between the two filtered cases gives little reason to credit the offsets alone. These numbers describe one image and cannot establish temporal stability.

Next, track the fork over frames 92 through 99 and compare with a denser ray grid at fixed physical footprint. Look for a tine disappearing as the water moves.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/95afa9994bca0543a832c66b0316cff1b9262fcf/bridge/tideglass.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
