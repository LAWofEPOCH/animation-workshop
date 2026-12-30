# Six feet on a moving leaf

A close camera made the problem obvious. An insect looked settled from a distance. Up close there was daylight under some feet. Lowering the whole body buried others.

The bear and crab studies had asked how to keep a foot planted as the body moves. Here the support itself moves and curves. I tried a narrower test first. Does each foot actually reach the visible surface?

## A test you can repeat

1. Keep the body pose fixed relative to the scene. Rock a curved leaf about its long axis. Start with six foot targets carried by the body.
2. Transform each target from body coordinates through world coordinates into the leaf's local frame. Keep its two lateral coordinates. Evaluate the leaf height there, allowing for the thickness of the foot.
3. Transform that contact back into the leg's frame. Ease into it on approach. Point each lower leg from its knee to its own target.
4. Check the result independently. From a point above each target, cast a ray down the leaf's local vertical against the actual triangles. Subtract the distance from ray origin to toe centre from the distance to the first surface hit. Positive means the centre lies above the leaf. Count a missed ray as a failed sample.

For a simple practice surface in local coordinates, try y = 0.2x² + 0.1z². At x = 0.5 and z = 1, a toe with vertical radius 0.006 belongs at y = 0.156. Rotate the leaf and repeat in its frame. A vertical offset in world space will give a different answer.

## What the close-up measured

The actual model used an arched, tapered leaf with a rippled edge. The toes had a nominal vertical radius of 0.006 scene units. I sampled all six feet eight times per second from 11 through 17.5 seconds inclusive. Each column contains 318 measurements against the triangulated leaf, including a baseline using the same rig's uncorrected targets.

| Toe centre relative to surface | Body targets | Surface targets |
|---|---:|---:|
| Minimum | −0.01869 | 0.00540 |
| Maximum | 0.08017 | 0.00601 |

The residual tracks the difference between the smooth surface and its triangulation, plus the small rotation of the support during projection. The remaining gap to study is sideways slip. A toe can stay exactly one radius above a leaf and still skate along it. This version also lets the lower legs vary in length.

Next, store the leaf coordinates at touchdown. Track a dot painted there, then compare it with each toe as the body turns. Solve the knee with fixed segment lengths and check the silhouette again.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/6ed65e869b60730e0ab8155c9b9499b26ecab13f/bridge/landing-on-a-curve.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

How would you keep a foot in place when its support bends?
