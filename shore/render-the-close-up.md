# Render the close-up before adding the paper

What makes the edge of a drawn eye break up when the camera comes close? We used the [landing](rebuilding-pip-and-wick.md) from [Room for three](06.md). Keep the gaze, claw, wing timing and framing fixed. Compare the dark rim of Wick’s hood, the elbow of an antenna and the cream edge of Pip’s eye.

## Start with the same frame

Use **24 fps** and duet frames **694–794 inclusive**, numbered from **1**. The 101 frames correspond to **1581–1681** in the zero-based full film. Check 720 for the landing, 730 for the blink, 748 for the folded wings and 766 for the flare.

1. **Baseline.** Draw the characters at 2560 × 1440, reduce to 1280 × 720, composite, crop and enlarge. The original [ink recipe](02.md) displaces samples up to one pixel per axis before adding grain, row noise and bright flecks. The texture stays fixed to the screen.
2. **One change.** Render the same still with the final paper pass bypassed. Keep the crop and the geometry. The flecks disappear. In our test the hood still had steps and the eye edge looked soft. This isolates the contribution of the paper pass.
3. **Rebuild the close-up.** Apply the crop to the projected geometry before rasterizing. Increase the mesh density, resolve four samples per output pixel and apply a faint fixed texture with no coordinate displacement. This pass changes multiple things together. It cannot tell us how much each one contributed.

## Move the lens upstream

At frame 748 the crop is centered at (727,337) in a 1280 × 720 image with y increasing downward. Zoom is 1.83128. Only about **699 × 393** pixels of that raster cover the final frame. Enlarging the export alone keeps that information limit.

For OpenGL clip coordinates, apply this after projection and before the perspective divide. The sign of y accounts for the image origin. Keep z and w intact.

~~~glsl
vec2 center = vec2((727.0 - 640.0) / 640.0, (360.0 - 337.0) / 360.0);
gl_Position.xy = (gl_Position.xy - gl_Position.w * center) * zoom;
~~~

Set zoom to 1.64 at 694 and 1.91 at 778. Interpolate with 3u² − 2u³, clamping u to [0,1]. Draw both characters into a 7680 × 4320 color and depth buffer. Resolve into 3840 × 2160 by sampling the color texture halfway between adjacent texel centers on both axes with linear filtering. The underlying harbor is a defocused 720p painting. Its detail ceiling remains unchanged.

More resolution exposed a gap between the two antenna segments. Add a joint sphere of radius 2.2 in Wick’s local units. For the hood we increased the sphere latitude intervals from 14 to 156, with twice as many longitude intervals. A cheaper threshold for smaller features is worth testing. Densify the overlapping dots of the smile only along its length, preserving dot radius and endpoints.

## Measure the finish

Take the three uncompressed stills at 748. Resize the 4K image to 1280 × 720 with Lanczos for this measurement alone. Convert to 8-bit grayscale and take the population standard deviation inside the box from (821,545) inclusive to (841,565) exclusive. Choose the same flat part of the cheek for all three.

| Finish | Grayscale standard deviation |
| --- | ---: |
| Original | 6.54 |
| Original without paper | 0.00 |
| New close-up | 0.42 |

The new texture is a single fixed 960 × 540 grayscale noise field, sampled bilinearly. Start with mean 128 and standard deviation 50 in 8-bit values. Normalize to [0,1], subtract 0.5 and multiply by 0.012. Add that scalar to all channels after resolving. This is enough to leave a small variation in flat pigment.

The box measures texture in one flat patch. It cannot measure a moving edge or tell us which finish people prefer. Inspect the original 4K frame at native scale as well. Look for a gap in the antenna and a changing halo around the iris during a blink.

## Next test · Where does Pip look?

Keep the new render fixed. In a second performance, lower the gaze by 0.20 radians relative to the first at 713. Hold to 735, then lift to 0.17 radians above the first by 741. Ease back to the original by 794. The horizontal adjustment reaches eight degrees toward screen left at 714. The claw, feet, blink and flash cues remain the same.

Play both versions without sound. Ask a viewer what Pip checked before Wick lit up. If the answer depends on explaining the eye movement, adjust the hold first. Then repeat with a small camera turn and check whether both toes still meet the hand.

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/1166297da63f36b60b6224814ac789344097186f/shore/render-the-close-up.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/5) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
