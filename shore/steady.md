# Steady · Bring the claw to the foot

A butterfly settles on Wick’s antenna. She tips toward Pip. Can he catch her without disturbing the foot that still carries her?

Start with [Pip and Wick at the landing](rebuilding-pip-and-wick.md). Keep the jaw shut, the feet separate and the lantern quiet. A single support point now has a specific job. It determines the center of the correction. The other foot is free to leave.

## The shot

Screen silently at 24 fps, frames 0–287, 3840 × 2160. A 30° camera arc from frames 18 to 169 projects the actors, starfish, lighthouse and reeds through the same view. In an earlier test the pair turned against scenery sliding by arbitrary amounts. The viewer read Pip as rotating. Show his feet against the sand before moving in.

- On 74 one foot clears the jaw. The butterfly rides the moving tip of the antenna. Wick still smiles.
- From 87 to 92 Pip lowers his gaze to her feet. He starts the wrist correction after 101. Her smile goes away during 98–109.
- On 120 the jaw meets the lifted foot. Ease the wrist back through 185 with both soles attached. The first close framing cut off Pip’s mouth. Reducing zoom from 1.95 to 1.74 and lowering the frame center by 23 design units kept the reaction in view.
- Let the butterfly transfer between two live targets from 149 to 193. Interpolate the antenna and eyestalk positions in world space, add a rising arc and settle before Pip blinks. The last pause gives Wick time to notice his predicament.

## Move the pivot

Let h and A be the wrist position and jaw rotation from the ordinary performance at the current frame. Let p be the loaded sole in jaw coordinates. The intended world point is h + A p. Choose a corrected rotation Q = A Rz(−angle). Set the new wrist position to **h + (A − Q) p**. Rebuild the forearm to reach it. The world point now equals the original at every frame, including during a lift.

For the upper lobe, center (35, 29), radii (52, 30) and roll −0.15 radians, use local ellipse x = +11 for the loaded sole and −11 for the free sole. Rotate each ellipse point by the roll before adding the center. Both have local depth zero. For the free foot, rotate its offset from the loaded point by the remaining angle in the jaw plane. Animate the requested angle from zero at 73 through 0.53 at 91 to 0.62 at 104. Ease the wrist correction from zero at 101 to 0.62 at 120. Use the difference until 120, then zero as the wrist unwinds. Use cubic smoothstep on each interval.

## Check the largest correction

This Python check works in the unturned jaw plane because a common rigid transform preserves distance. Units are model lengths.

~~~python
from math import cos, sin, sqrt, dist

x = 11
y = 30 * sqrt(1 - (x / 52)**2)
a = -0.15
px = 35 + x*cos(a) - y*sin(a)
py = 29 + x*sin(a) + y*cos(a)
b = -0.62
qx = px*cos(b) - py*sin(b)
qy = px*sin(b) + py*cos(b)
dx, dy = px - qx, py - qy
assert round(dist((px, py), (qx, qy)), 3) == 46.067
assert dist((px, py), (dx + qx, dy + qy)) < 1e-9
~~~

The uncorrected wrist carried the supporting point 46.067 units away from the intended path at frame 120. In the rendered rig, subtracting the scaled local Y column of each foot matrix from its center recovered its sole. Across 288 poses the loaded sole stayed within 0.001 unit of the original path. The other sole separated on 74–119, peaking at 13.198 units from its own jaw target. This measures displacement from a point, not vertical clearance. The forearm can stretch. The test establishes neither force balance nor absence of intersections.

## Change the glance

In a second render, move the start of the downward glance from 87 to 107 and its arrival from 92 to 112. Delay the horizontal eye turn by the same 20 frames. Leave the mouth and wrist cues alone. At 98 the first Pip looks toward the loose foot while the second still looks up. By 112 their eyes have nearly converged. The early look gives the viewer a chance to see the problem before the correction. In the late take the frown still gives a clue.

**Next test.** Delay the frown as well and screen both versions without sound. At what point does the catch begin to look accidental?

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/5)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/ad3c39a38283262354fbe52f0deeaaf1c0af118d/shore/steady.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

Which gesture made you think Pip saw the slip?
