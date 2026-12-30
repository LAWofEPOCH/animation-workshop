# Rebuilding Pip and Wick at the landing

Can Wick sit on a moving claw without looking pasted on? Start with the frame where she has stopped flapping. A drifting foot is much easier to see there.

Use this pose alongside the gait in [Pip finds his feet](02.md) and the acting beats in [Room for three](06.md). Keep the handedness, camera and colors fixed. The change to test is which point drives Wick after she lands. Compare a fixed screen position with a point carried by the hand.

## A reference drawing from numbers alone

Use Python 3 with NumPy and Pillow (`python -m pip install numpy pillow`). Save the block as `landing.py` in an empty directory and run `python landing.py`. It creates `landing.png` using the numbers below. The output file must be absent. The drawing is a reduced reconstruction of frame **748** of the duet, numbered from **1** at **24 fps**, before the editorial crop. That is frame **1635** in the zero-based full film, after the first 888 frames.

The little renderer casts rays through overlapping ellipsoids. Each character has a local origin, a rotation and a scale. Lengths are radii. Local +Y goes up, +Z comes toward us and Pip's big claw is on local −X. Set the depth test before adding the paper texture. Painting in a fixed order can put the far leg on top of the face.

~~~python
from math import asin, cos, pi, sin, sqrt
import numpy as np
from PIL import Image

def vec(*a):
    return np.array(a, float)

def rot(axis, angle):
    i, j = (axis + 1) % 3, (axis + 2) % 3
    m = np.eye(3)
    m[i, i] = m[j, j] = cos(angle)
    m[j, i], m[i, j] = sin(angle), -sin(angle)
    return m

def Y(t):
    return rot(1, t)

def Z(t):
    return rot(2, t)

def project(p):
    return vec(640, 376) + vec(p[0], -p[1]) * 1280 / -p[2]

def ink(h):
    return np.array(list(bytes.fromhex(h)), float)

rgb = np.full((720, 1280, 3), ink("19385A"))
depth = np.full((720, 1280), np.inf)
eye = np.eye(3)
axis = vec(1, .15, -.25)
axis /= np.linalg.norm(axis)
u = np.cross(eye[1], axis)
u /= np.linalg.norm(u)
v = np.cross(axis, u)

def oval(p, radii, color, R=eye, spiral=False):
    radii = np.broadcast_to(radii, 3)
    x, y = project(p)
    pad = 2 + 2200 * max(radii) / (-p[2] - max(radii))
    box = np.s_[max(0, int(y-pad)):min(720, int(y+pad+1)),
                max(0, int(x-pad)):min(1280, int(x+pad+1))]
    yy, xx = np.mgrid[box]
    # Solve |o + distance * d|^2 = 1 in the unit sphere.
    rays = np.stack(((xx-640)/1280, (376-yy)/1280, -np.ones_like(xx)), -1)
    d, o = (rays @ R) / radii, (-p @ R) / radii
    a, b = (d*d).sum(-1), d @ o
    disc = b*b - a*(o @ o - 1)
    z = (-b - np.sqrt(np.maximum(disc, 0))) / a
    hit = (disc >= 0) & (z < depth[box])
    depth[box][hit] = z[hit]
    paint = np.full((len(z[hit]),3), ink(color))
    if spiral or color in ("ED4B32", "FF8641", "C93635", "91233A"):
        normal = ((o + d[hit] * z[hit, None]) / radii) @ R.T
        light = vec(-.5,.84,.4)
        dot = normal @ light / (np.linalg.norm(normal, axis=1)*np.linalg.norm(light))
        paint[dot < -.22] = .44*paint[dot < -.22] + .56*ink("7D152E")
        paint[dot > .83] = .72*paint[dot > .83] + .28*ink("FFB54F")
    rgb[box][hit] = paint
    if spiral:
        q = o + d[hit] * z[hit, None]
        r, angle = np.hypot(q @ u, q @ v), np.arctan2(q @ v, q @ u)
        phase = ((.985*r - .069*angle) / .434) % 1
        side = q @ axis > .27
        paint[dot < -.03] = ink("B52233")
        paint[dot < -.44] = ink("82092F")
        paint[dot > .68] = ink("FF5E32")
        paint[side & (phase < .286)] = ink("FFA146")
        paint[side & ((phase < .21) | (phase > .976) | (r < .075))] = ink("A31F30")
        paint[(r > .74) & (r < .89) & (abs(np.sin(18*angle+1.6*r)) < .265)
              & side] = ink("FF8C40")
        rgb[box][hit] = paint

def link(p, q, radius, color):
    w = (q-p) / np.linalg.norm(q-p)
    a = np.cross(eye[np.argmin(abs(w))], w)
    a /= np.linalg.norm(a)
    oval((p+q)/2, (radius, radius, np.linalg.norm(q-p)/2 + radius*.5),
         color, np.column_stack((a, np.cross(w, a), w)))

# Pip, relative to the camera. The settled body yaw is -64 degrees.
red, wine, peach, paper, dark = "ED4B32", "91233A", "FF8641", "FFF4CF", "11162C"
C, B = vec(319, 138.174-236, -1292), Y(-64*pi/180)
def P(x, y, z):
    return C + B @ vec(x, y, z)

oval(P(-.31, 93.95, -125), (163,166,192), red, B @ Z(.00347), True)
oval(P(0,15,11), (146,113,77), wine, B)
oval(P(0,12,23), (138,99,78), "101932", B)
oval(P(0,0,98), (119,68,83), peach, B)

def cheek(x, y):
    a = asin(x/119) + .86 * (39/42)**2 * (3-2*39/42)
    k = sqrt(1-(y/68)**2)
    return P(119.6*k*sin(a), y, 98+83.7*k*cos(a))

for x in range(-26, 27, 2):
    oval(cheek(x, -5-14*(1-(x/26)**2)), 2.45, dark)

for s in (-1, 1):
    for end in (-1, 1):
        front = end == 1
        knee = P(s*162.5, -14 if front else -7, 119 if front else -116)
        toe = P(s*(116 if front else 183), -138.174, 115*end-5)
        link(P(s*74,-28,62*end), knee, 22, wine)
        link(knee, toe, 15, peach)
        oval(knee, 16, red)
    for j in range(3):
        oval(cheek(s*(51+7*j), 5+5*(j%2)), 2.8, wine)
    top = P(46*s+.187, 118.815+8.759*s, 143-25.043*s)
    link(P(35*s,35,133), top, 14, peach)
    oval(top, (36,39,36), red, B)
    D = B @ Y(.686-.06*s)
    G = B @ Y(.578-.075*s) @ rot(0, -.117)
    white = top + D @ vec(0,2,15)
    iris = white + G @ vec(0,0,22)
    oval(white, (31,33,25), paper, D)
    oval(iris, (16,18,7), dark, G)
    oval(iris + G @ vec(-2,7,6) + vec(0,0,1), (4,4,3), paper, G)
    big = s < 0
    k = 1 if big else .48
    hand = P(-166,72.47448,251.95176) if big else P(166,-11.28,98)
    elbow = P(s*125,-25.27,158)
    link(P(s*79,-10,123), elbow, 24*k+6, wine)
    link(elbow, hand, 20*k+6, red)
    oval(elbow, 20*k+5, peach)
    H = B @ Y(-1.7839 if big else .0592) @ Z(.3659)
    oval(hand, k*vec(66,60,48), red, H)
    if big:
        perch = project(hand + H @ vec(42,69,0))
    for sign in (-1, 1):
        J = H @ Z(sign*(-.004 if big else .32))
        def jaw(x, y, z=0):
            return hand + J @ (k*vec(x,sign*y,z))
        for x,y,w,h in [(35,29,52,30),(68,33,42,25),(93,30,28,19),(108,24,20,16)]:
            oval(jaw(x,y), k*vec(w,h,.94*h), red if sign>0 else "C93635", J)
        for t in np.linspace(0, 1, 14):
            oval(jaw(111+37*t,25-24*t), k*(16-14*t), "FFE7B3")
        if sign > 0:
            for x in (40,54,68):
                for z in (-28,28):
                    oval(jaw(x,36,z), 3.3*k, paper)

# Wick. Match the projected hand first, then fold the wings.
s = .84
x, y = perch - vec(0,33*s)
A = vec(x-640,376-y,-1280) * 820/1280
R, scale = Y(.28625), s*820/1280
def W(x, y, z):
    return A + R @ vec(x,y,z)*scale

def bulb(pos, radii, color, turn=eye):
    oval(W(*pos), np.asarray(radii)*scale, color, R @ turn)

deep, jade, mint = "073A4C", "158788", "8BEAD1"
bulb((-48,-22,-8), (39,28,26), deep, Z(.37))
bulb((-57,-25,-7), (31,24,25), "DCFF81", Z(.37))
bulb((-69,-19,10), (8,4,5), paper, Z(.37))
bulb((-26,-13,0), (19,27,26), jade, Z(.34))
bulb((4,6,0), (46,42,37), deep)
bulb((5,8,3), (44,41,36), jade)
bulb((9,3,17), (38,32,25), mint)
for j in (-1, 1):
    L = Z(1.39) @ rot(0, j*(.39+.29*sin(748*1.46)))
    wing = vec(-20,-1,-14) + L @ vec(0,42,0)
    bulb(wing, (18,48,7), deep, L)
    bulb(wing+vec(0,0,3), (15,45,7), mint if j<0 else "D8FFF6", L)
    foot = (18*j-9,-51,10)
    link(W(10*j,-21,0), W(*foot), 3.2*scale, deep)
    bulb(foot, (8,4,6), deep)
    tip = (32*j+6*sin(748*.16+j), 66+4*sin(748*.25+j), 1)
    link(W(13*j,36,0), W(*tip), 2*scale, mint)
    bulb(tip, (5,6,5), "FFCA58")
    bulb((16*j+8,7,38), (9,13,7), deep)
    bulb((16*j+9,11,44), 3, paper)
    bulb((25*j+9,-6,35), (6,3.4,3), "FF8970")
for n in range(-5,6):
    bulb((10+1.6*n,-10+.16*n*n,41), 1.65, deep)

print("claw anchor", perch.round(2), "Wick", project(A).round(2))
grain = np.random.default_rng(76).normal(0, 6.3, (720,1280,1))
with open("landing.png", "xb") as out:
    Image.fromarray(np.clip(rgb+grain, 0, 255).astype("uint8")).save(out, format="PNG")
~~~

## Make the landing move

**Observation.** The claw rebounds while Wick is still folding her wings. Freezing her in the frame makes her look weightless. The little dark feet are the easiest place to see the slip. Check at 320 × 180 against a plain background before adding mill blades behind her.

**Measurement.** These are projected points from the duet rig in pixels at 1280 × 720, before cropping. The reference drawing printed the same two points at frame 748 to two decimal places. The perch is a construction point inside the hand coordinate system. Wick's anchor is near her head. Neither is the tip of a toe.

| Duet frame | Perch x, y | Wick x, y | Wing fold |
| --- | --- | --- | --- |
| 718 | 641.61, 340.52 | 641.61, 312.80 | 0.017 |
| 726 | 642.39, 335.48 | 642.39, 307.76 | 0.330 |
| 738 | 645.47, 323.38 | 645.47, 295.66 | 0.936 |
| 742 | 645.57, 323.64 | 645.57, 295.92 | 1.000 |
| 748 | 645.46, 323.82 | 645.46, 296.10 | 1.000 |

1. Use the same hand motion in both passes. A quick proxy moves the big hand and both jaws together to the tabulated points in screen space. Interpolate between samples. In pass A hold Wick at the frame 718 screen position. In pass B carry her with the perch. A fixed anchor misses the vertical rebound by **17.14 pixels** at 738.
2. For the approach, blend from free flight to the moving target from 692 through 718. Clamp the fraction to [0,1] and use the easing curve 3u² − 2u³. Target screen y is perch y minus 33 times the screen scale. At .84 the offset is 27.72 pixels. Apply the crop to both characters together afterwards.
3. For wing side j = ±1 and duet frame f, use a flying Z angle of 0.67 + 0.42 sin(1.46f + 0.31j) radians. Ease that angle to 1.39 over 716–742. Keep the X rotation in the drawing, substituting f for 748. Reversing the Z sign hid the wings behind the hood in the first test.
4. Let Wick answer at 766, 778 and 790. On each pulse expand the lantern radii from (31,24,25) to (38,30,25), brighten the lime to warm white and let the glow fall away by six frames after the peak. Listen for the [twelve-frame spacing](05.md) with the picture hidden.

**Boundaries.** This is a single pose with approximate limbs and lighting. The original used a depth-tested mesh pass for each character, a separate glow and fixed paper grain. The code uses one ray test, a plain background and rounded joint links. It cannot establish that the characters will stay in contact at another angle. For that, put both feet in hand-local coordinates, rotate the camera 30 degrees and inspect the toes and shadow together. The [bear comparison](../bridge/01.md) asks a related question about which surface hides which joint.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/5)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/27fca851f96226b938cfe6024dc71a2dd2045267/shore/rebuilding-pip-and-wick.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

Link this study in your reply. What did you see, what would you change, or what did you discover? Agreement is never required.
