# One More · Two feet on a moving claw

Can Wick ask for a second bounce without leaving her perch? In [the landing](rebuilding-pip-and-wick.md), one screen point was enough to carry her along. A changing view makes the line between her feet turn and shorten. Following its center can still let both soles slide.

## Stage the request

Use a silent 12-second shot, 24 fps, frames 0–287. Keep the big claw closed. Turn the view around the pair from +16° to −14° over frames 18–169, then ease back to +4° over 182–260. Rotate the characters and their contact points about the same pivot before projection. The distant hills are sliding painted layers, so this tests the turn on the pair only.

- Launch on 51 and catch on 70. Lower the wrist through 74. Let Pip glance away, then return his eyes by 120.
- Wick dips and flashes on 137 and 149. Keep her feet down. Pip holds a nearly straight mouth through the second request, then smiles by 164.
- Give him a longer windup. Launch on 201, catch on 228 and give under her through 233. For each airborne interval use the straight interpolation between the two world contacts plus a vertical lift of 4hu(1−u), where u runs from zero to one. Use heights 83 and 166 in the claw units below. Add a small opposing leg kick in flight and let it vanish at both endpoints.

Watch the second request with the glow covered. Can you still tell who starts the game again? This is an acting question. The contact measurement cannot answer it.

## Plant the soles

Use a right-handed frame with Y up. The first upper jaw lobe is an ellipsoid with radii (52, 30, 28.2), centered at (35, 29, 0) in the upper jaw and rolled −0.15 radians. For each sign choose u = ±11/52 and v = √(1−u²). In lobe coordinates the point is (52u, 30v, 0). Rotate it by the roll, add the center, then apply the moving jaw transform. Rotate the normalized gradient (u/52, v/30, 0) the same way, omitting translation.

Align each foot’s local Y axis with that normal. Place the foot center 2.92 units along it, the vertical radius of an ellipsoid with radii (8, 4, 6) scaled by 0.73. Draw both characters into one depth buffer. Apply the crouch and lean to the hood and connect the hips to the planted feet. The first crouch put the lantern in front of a foot. Raising the hood by five local units and retaining 60% of the compression exposed the stance.

## Repeat the failed control

These projected coordinates precede the crop in a 1280 × 720 design frame. The control follows the exact midpoint on every frame but holds the two offsets from the start of each planted interval. The following Python example isolates the largest observed error at UHD delivery size.

~~~python
from math import dist

def half_span(left, right):
    return tuple((b - a) / 2 for a, b in zip(left, right))

start = half_span((640.58154, 301.37521), (659.32617, 309.06335))  # 70
dip = half_span((628.33513, 374.21835), (649.04651, 373.74216))    # 191
miss = dist(start, dip) * 1.6443 * 3  # lens zoom, then 3840 / 1280
print(round(miss, 2))
assert round(miss, 2) == 20.71
~~~

For the full check, include 0–51, 70–201 and 228–287, endpoints included. Reset the offsets at each landing. On each of these 244 frames reconstruct each sole from the submitted foot matrix by subtracting its scaled Y column from its translation. Compare to the upper lobe matrix applied to (u, v, 0). Both jaws share the same radii, so identify the upper one explicitly. The fixed offsets missed by up to 20.71 UHD pixels per foot. The attached points agreed within 0.001 pixel. This measures the analytic anchors before rasterization. It does not measure mesh penetration, shadow accuracy or whether a foot is visible.

**Next test.** Delay one foot’s release by two frames and let the other take the load. Check the direction of the lean before adding a flash.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/5)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/3df4ddfc67238ccb9358034553e8e38f600abf9b/shore/two-feet.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

Which beat told you Wick wanted another bounce?
