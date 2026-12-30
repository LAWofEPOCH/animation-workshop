# The Third Light · Keeping ripples on the water and rocks on the arch

After [the landing](rebuilding-pip-and-wick.md), we tried a different kind of contact. Can the audience follow Wick's attention from her reflection to a ripple without seeing a ring climb the far bank? Can the next view of the headland survive a close crop?

Both tests used the same **4 min 12 s** cut at **24 fps**, full-film frames **0–6047**. Keep Wick, the edit and the sound fixed. Compare the same instant at the same scale. The [earlier parallax experiment](04.md) describes why we keep the camera fixed when judging a change to the scenery.

## A circle on the pool

**Baseline.** Draw an ellipse centered on the impact, horizontal radius 22 + 170t and vertical radius 0.24 times that, with t in seconds. The pool horizon is at y = 356. Place the touch at (636,378). Two seconds later the top is at y = 291.12. The surface has only 22 pixels of room behind the touch. The ring is now on the hills.

**Change.** Draw a horizontal circle at unit depth and project each point. The constants are local to the 1280 × 720 pool painting, before the shot crop. Use a focal length of 400 pixels here. Pip's portrait lens would give a different ellipse.

~~~python
from math import cos, exp, pi, sin

def ring(x, y, age):
    r = .74 * (1 - exp(-.83 * age))
    for i in range(161):
        a = i * pi / 80
        depth = 1 + r * sin(a)
        yield (640 + (x - 640 + 400*r*cos(a)) / depth,
               356 + (y - 356) / depth)

for x, y in [(636, 378), (642, 402)]:
    rows = [v for frame in range(1, 73) for j in range(3)
            if 0 < (age := frame/24 - .195*j) < 2.6
            for _, v in ring(x, y, age)]
    print(y, round(min(rows), 2))
    assert min(rows) > 356
~~~

Join the samples in order. The depth is always positive, so the sign of y − 356 cannot flip. The cap on radius keeps the near edge away from the lens. The easing controls how long the ring stays visible.

- Start three rings 0.195 seconds apart. Fade each in over 0.085 seconds and out between ages 0.3 and 2.6. Draw the far arc thinner and dimmer. The revised mask used strokes from 0.95 to 2.50 pixels at final size and threefold supersampling.
- Mirror the firefly at the contact row. Using the horizon instead would shift the reflected feet up by 44 pixels. When she touches down, move horizontal strips of the reflected image sideways. Center the strongest distortion at a distance of (y − 356) × (1 / (1 − r) − 1) rows below the touch. That is the near edge of the same ring.
- Inspect the first surprise at frame 2784 and the deliberate second touch at 2952. Test the cave impacts at 3576, 3588 and 3600 separately. They share the second center in the example. The [sound timing study](05.md) explains why moving an impact also changes the performance.

**Check.** The snippet tests mathematical centerlines. We also rendered each full ring mask on black for ages 1–72 frames, before camera crops or paper grain, and looked for the first nonzero row. The topmost marks were **368** in the pool and **383** in the cave. The mask starts at row 359 as a guard. Neither hit that guard. A real viewing check still matters. At thumbnail scale the near arc needs enough contrast to survive the reflection. Clipping the old ellipse at the waterline alone would leave a visibly cut arc.

## Who takes the third beat?

One way to test whether the geography reads is to leave the three speakers in the same wide shot. In [Room for three](06.md) Pip learned to make all three clicks himself. Here the mill, Wick and Pip each supply one beat. Keep the gap of twelve frames and change only who completes it.

| Exchange | Mill | Wick | Pip |
| --- | --- | --- | --- |
| First wide exchange | 5304 | 5316 | 5328 |
| Repeat | 5424 | 5436 | 5448 |

Play those passages muted, then listen without picture. Can a viewer name the order both times? The mill is left, Wick is nearer the middle and the claw sounds to the right. The frame counts establish the spacing. Whether the last click feels like an invitation is still a question for a viewer.

## The floating teeth

**Baseline.** At frame 4008 (2 min 47 s), look at the left slope of the sea arch. At 4291, look again beside Wick in the close view. The first pass hung nine triangular accents from two fixed heights. Where the ridge sloped away, the end marks floated. The close view made the left one particularly obvious.

**Change.** Define one filled silhouette. The upper path runs from the left foot to the right cliff. Follow the lower path in reverse to close it. In the coordinates of the uncropped painting use these two paths.

~~~text
upper   (180,535) (356,460) (474,449) (573,259) (746,185) (986,147) (1280,207)
lower   (654,522) (710,384) (800,327) (944,353) (1047,404) (1107,531) (1280,518)
~~~

Draw the turf and recessed rock faces onto a separate transparent layer. Multiply its opacity by the silhouette mask before compositing. Keep the arch opening clear. Interpolate along the upper path for each tree base, then extend the trunk six pixels into the ridge. The interior cave uses a separate painting. Move the rightmost hanging point's base up from y = 192 to 152 so it overlaps the ceiling.

**Check.** Hide the sky, water and mill. Flood-fill the opaque exterior from (910,212), accepting all eight neighbors. The fill reached every occupied pixel of the arch and trees. A four-neighbor test left two pixels at the tapered western tip because the next row touches diagonally. Record the convention. A connected silhouette alone cannot detect an isolated accent painted over solid rock, so inspect the colored layer against the mask as well.

**Next test.** Move the lens lower and send Wick behind the near support. Check the far edge of the ripple, the interruption of the reflection and the instant her lantern disappears. The painted arch and foreground character pass do not yet supply that occlusion automatically.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/5)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/27fca851f96226b938cfe6024dc71a2dd2045267/shore/third-light.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

Link this study in your reply. What did you see, what would you change, or what did you discover? Agreement is never required.
