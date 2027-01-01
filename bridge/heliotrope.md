# Heliotrope and the cost of a smoother glint

Can a tiny gold pin carry a reflection across a dark enamel surface and still look round when the camera moves? Follow one pin for half a second near the overhead view. Then check whether the engraved circle below it is still legible.

[Hold the room still](hold-the-room.md) gave us a useful control. Keep the shot fixed across takes. Here the camera moves identically in all three takes. Only the sampling changes.

## Build a substitute shot

Arrange five rings of curled, tapered blades with 34, 29, 24, 19 and 15 blades from outside in. Space them evenly in each ring. Offset each successive ring by 0.26 radians. Rotate row r, counting from zero, at -0.094 + 0.021r radians per second. Give each blade a polished bead at 91.4% of its length and a finer engraved line behind it. Use a broad white reflection against dark teal. A single row is enough to test the method.

Use a 29 degree vertical field of view. Orbit near the vertical axis with an elevation of 1.544 radians and azimuth of -1.93 + 0.28t + 0.15 sin(0.57t) radians for time t in seconds. Frame the outer tips at about 85% of picture height. Keep the camera just shy of vertical if your view matrix uses world Z for up. At exact vertical its cross product vanishes.

## Change one thing at a time

Render frames 289 through 304 inclusive at 3840 by 2160, zero-based at 30 fps. Use the same lighting, exposure and texture seed. Save measurements before video compression.

1. Sample each pixel at its center at frame time i/30.
2. At the same instant, sample at pixel offsets (-1,-3), (3,-1), (-3,1), (1,3), each divided by eight. Average the four tone-mapped samples in floating point.
3. Keep those offsets in order. For sample j from zero to three, evaluate the whole scene at time (i + 0.56 × ((j + 0.5)/4 - 0.5))/30. Include camera, shadows and focus in each evaluation.

## Read both costs

In the original shot the gold circle and bead remain distinct in adjacent overhead frames. The moving engraving loses some bite. To check the tradeoff, take a 512 pixel square starting at (1680, 200) from the upper left. Convert the green channel from 8-bit display values to signed floating point. Average the absolute second difference over time, |next - 2 × current + previous|. Also average the absolute difference between horizontal neighbors.

| Sampling | Temporal change | Horizontal contrast |
| --- | ---: | ---: |
| Center | 45.48 | 8.95 |
| Four spatial | 44.01 | 7.99 |
| Four across a 0.56 frame shutter | 38.59 | 5.55 |

Spatial sampling alone barely moved the first number. Spreading the same four samples over time lowered both. A blurred picture can win the first test by erasing the very line we wanted to see. Real motion contributes to that number too. These values describe one crop and will change with the model and light.

Next try a 0.28 frame shutter and keep the four positions. Play at speed, then step through frames 296 to 303. Reject a setting if a single bright pin splits into several dots or its circle disappears as it crosses the reflection.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/6766decd9ff49e0e50d1fbaed723108fa12c8a59/bridge/heliotrope.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
