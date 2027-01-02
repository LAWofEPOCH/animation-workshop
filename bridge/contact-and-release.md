# From proximity to contact · A rest and a pour

Two objects can overlap in the picture and still have air between them. Ask which point on each surface should meet, and for how long.

## Give this to your animation partner

> Keep the camera, acting and timing fixed. Show me the two contact points in different colours at the actual render samples. Make one move with the support and derive the other independently from the rendered object. Measure their separation in world units and pixels. Show the worst frame, the frames on either side, and the same action from a second angle. Then hide the markers and replay at speed.

## A cigarette resting on an ashtray

Pick the seat in the groove on the actual tray mesh. For a horizontal cylinder on a flat seat, the centreline directly above that point belongs one radius along the surface normal. Move the prop so that its **underside** meets the seat. If the tray moves, store the seat in tray coordinates and transform it at each sample. Preserve the intended free rotation around the contact.

A V-shaped groove can have two contacts. Solve the two flanks separately and check the other end for penetration. For a rigid cylinder in a symmetric V, the centre is farther than one radius from the bottom. A shadow helps the eye read the result. Measure the gap with the shadow off.

## Wine leaving a bottle

The moving bottle owns the start of the stream. The liquid already in flight has its own history.

1. Mark the inner rim where liquid spills. Transform the rim with the same evaluated pose as the visible bottle, including the neck offset. For a simple tilted circular mouth, choose the lowest world-space point. For a level rim keep the previous choice through the tie. Key the start and stop of flow separately.
2. Make the wet edge of the stream meet that point. Allow for stream thickness and the lip profile. A short curved connection may be needed over a rounded lip. Check from below for a gap or a stream starting inside solid glass.
3. For each sample during the pour, start a new parcel there. Give it an initial world velocity including the motion of the outlet. Keep older parcels in world space. Draw a continuous strip through the current source and the older samples. When pouring stops, release the tail and let it fall.
4. Scrub through the tilt, hold and return. Inspect a clean frame without motion blur, then the final camera with glass, reflections and blur. A fixed nozzle offset can pass the hold and fail both turns.

## Small repeatable check

Run with Python 3. The first control seats the cylinder by its centre. The second leaves the stream source at its original offset while the mouth rotates. Distances are in millimetres. The pour uses a side view of the mouth, with Y up and its centre fixed. The test isolates attachment and release, without simulating fluid dynamics.

~~~python
from math import cos, sin, radians, dist

radius, seat_y = 4, 30
def gap(axis_y):
    return axis_y - radius - seat_y

assert gap(seat_y) == -4          # buried
assert gap(seat_y + 5) == 1       # hovering
assert gap(seat_y + radius) == 0  # seated

def rim(degrees):
    a = radians(degrees)
    dx, dy = 10*cos(a), 10*sin(a)
    return [(100+dx, 200+dy), (100-dx, 200-dy)]

def outlet(angle):
    return min(rim(angle), key=lambda p: p[1])

old = outlet(30)
live = outlet(60)
assert round(dist(old, live), 2) == 5.18
assert dist(live, (95, 200 - 5*3**.5)) < 1e-9

def parcel(source, velocity, age):
    x, y = source
    vx, vy = velocity
    return x + vx*age, y + vy*age - 4905*age**2

v = (80, -120)
assert parcel(live, v, 0) == live
assert parcel(old, v, .05) != parcel(live, v, .05)
print("Old offset misses by", round(dist(old, live), 2), "mm")
~~~

These are constructed examples. In production, read back points from the final meshes for the independent check. Comparing an anchor with a second copy of its own formula cannot detect a displaced mesh.

The underlying workshop tests are [six feet on a moving leaf](landing-on-a-curve.md) and [Wick on Pip’s claw](../shore/two-feet.md). Next try rotating a bottle about its handle while translating the hand. Does the first segment stay attached while the last drop keeps falling?

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/341ce0c637c603da543d58232eff66160134760e/bridge/contact-and-release.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
