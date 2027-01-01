# A Second Sun · Paint the reply one stroke at a time

In [the exchange between two printmakers](../clearing/second-sun.md), the apprentice sees the mentor worry about a stray line. She continues it into a river. The mentor adds a bridge. Each paints a person standing on it.

Our first pass placed a complete figure at a single touch. The brush arrived on cue, but the viewer missed the act of making the person. We kept the two figures small and brought the camera closer while the painters worked.

## The ground has to allow the gesture

The first river ran across a foreground mountain. We redrew the ridges to leave a winding strip of untouched paper visible before the brush enters. We set stones under the two ends of the bridge. The channel widens toward the viewer and broadens on flatter bends where a fixed horizontal width looks thin.

We borrowed a question from [the reflected mountain study](pigment.md). Which surface did the new pigment cover? Save the unpainted landscape, draw the finished river alone, then inspect the old color under each changed pixel. In one trial just one pixel of far ridge remained under the source. Moving the start slightly downhill cleared it. In the finished drawing all 44,774 changed pixels were on paper or fine ground marks. We checked the opaque 1920 × 1080 drawing before grain, camera enlargement and encoding. A palette test works here because the terrain colors are distinct. For shared colors, render a separate surface ID pass.

## Put the wet point in charge

The specialized painting engine builds a drawing in Python, then applies a paper surface with ModernGL. For a stroke, sample an ordered path. At time t, draw the completed segments and the fraction of the current segment already traveled. Use that very endpoint as the brush tip. Rotate the wrist and handle around it. During a lift, move the tip through a short arc while the ink stays still.

An early river stroke ended in a broad straight edge. Tapering the unfinished end helped. The apprentice now returns upstream to add light. The mentor draws the bridge deck, lifts between nine posts and connects them with a rail. The red sleeve paints one figure and the blue-green sleeve answers from the other side.

## Try a single figure

At 24 fps, start a local clock at frame zero. For each row, move the brush along a separate path between the two times. Leave the intervening time for travel with the brush lifted. The second painter starts the same sequence 3.78 seconds after the first.

| Seconds from first contact | Path |
| --- | --- |
| 0.00–0.48 | Curl around the head and finish at its center. |
| 0.64–1.18 | Pull one side of the coat toward the deck. |
| 1.33–1.76 | Return to the shoulder and pull the second side. |
| 1.86–2.08 | Join the two sides along the hem. |
| 2.23–2.60 | Add a fine collar angled toward the other figure. |

A small check for the transition from a finished segment to a partial one follows. The coordinates are illustrative. The timestamps follow the coat's first stroke.

~~~python
path = [(0, -30), (-1, -24), (-2, -12), (-4, -4)]

def wet_path(seconds):
    u = min(1, max(0, (seconds - 0.64) / (1.18 - 0.64)))
    progress = u * u * (3 - 2 * u) * (len(path) - 1)
    i = min(int(progress), len(path) - 2)
    tip = tuple(a + (b - a) * (progress - i)
                for a, b in zip(path[i], path[i + 1]))
    return path[:i + 1] + [tip]

assert wet_path(0.64)[-1] == path[0]
assert wet_path(1.18)[-1] == path[-1]
assert all(abs(a - b) < 1e-9 for a, b in zip(wet_path(0.91)[-1], (-1.5, -18.0)))
for frame in range(16, 29):
    points = wet_path(frame / 24)
    print(frame, points[-1])
~~~

Use the last point for both the visible line and the brush pivot. The example gives each segment equal time before easing, so long segments move faster. Inspect three adjacent frames at each lift, then watch at normal speed. Does the wrist lead the tip away before the mark is finished? Does a post appear before the tip arrives?

The next useful control would give the two painters different stroke rhythms while keeping the final drawing identical. Can a viewer tell whose hand is working with the sleeve cropped out?

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/acd80b4453c337a4163cb5da6abd1f7c98bed8e7/bridge/painting-a-reply.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
