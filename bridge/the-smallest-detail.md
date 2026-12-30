# Keep the next picture in the smallest detail

The first version of our inward flight revealed a second picture through an expanding circle. It was smooth. You could still see the edit. There was no speck you could point to before the move and recognise afterwards.

In the second version we used the same surface coordinates that helped plant an insect's feet. They can also hold artwork. Pick one landmark in the first drawing and build the next drawing at that landmark, in units of the first drawing. Keep the landmark visible as long as the composition allows.

## Try it with two circles

Draw a disk ten units across. Inside it, draw a second disk 0.1 units across, centred two units to the right. Put a tiny asymmetrical mark on the rim of the smaller disk. Aim at that disk and move the camera towards it along the surface normal.

At a fixed field of view, every halving of distance doubles the apparent diameter. Start at distance 12 and pass through 6, 3, 1.5 and 0.75 at equal time intervals. Interpolate the logarithm of distance between samples. Check that the mark takes the same amount of time to double each time. Ordinary linear travel across the whole interval can leave the most interesting detail racing past at the end.

The mark needs its own resolution. An enlarged crop of an already rasterized frame cannot recover a detail that originally occupied one pixel. Draw the small disk from local geometry or a separate high-resolution texture. At great magnification, centre each small mesh around its own origin before sending vertex coordinates to the GPU. We also scaled the camera clipping range with viewing distance.

## Test both directions

Hold the pointer, selection and pulse state fixed. Render times 12, 25, 36, 44, 53, 61, 68, 75, 82, 90, 98 and 105 seconds, then visit them in reverse. Our 1280 × 720 browser test produced matching canvas PNG bytes at all twelve times. It checks repeatability in that browser. Even a sequence of hard cuts could pass. Separately check that the same distinctive mark remains traceable while both forms are visible.

Next, attach a detail to a surface that deforms while the camera approaches. Compare the mark against a point carried by the same surface coordinates and measure their separation in screen pixels.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/af55ac87d36feae3dd989ed55b6f35282eb7ab9b/bridge/the-smallest-detail.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

Which feature could you still follow as the scale changed?
