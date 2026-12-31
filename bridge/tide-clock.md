# The Tide Clock · One camera across two renderers

Pip clicks his claw. The red hand rises and falls back. Wick flashes. The green hand does the same. Can a viewer discover when the clock will keep a beat?

In [Hold the room still](hold-the-room.md), a separate set protected the room during a performance. Here the camera moves, and a character in the foreground casts light on a brass rim in the other pass. The two passes have to agree about position and time.

## Build the shot

1. Use 504 frames numbered 0–503 at 24 fps. Render a 3840 × 2160 RGBA set with Monument. Give the clock two hands starting at nine and three. Build layered wave cutouts in front of a small boat. Check frame zero. The first boat showed a red sliver below the waves. A solid bottom rail hid the sail until the lift.
2. Render the characters in ModernGL over each set frame. Use a vertical field of view of 24.8 degrees, Y up, no roll, no lens shift and the same eye and target for both passes. Multiply the eye and all positions by 100 for the character pass. Leave direction vectors normalized. Treat the set as an opaque background. A character passing behind a gear would need depth or a separate foreground layer.
3. Feed Wick’s body position into a moving point light on the set. Put the smaller drawn glow at the tip of her lantern. Compare the **same body anchor** across the two projections. The brightest pixel on polished metal can move even with perfect registration.
4. For this shot, use zero shutter width. Monument evaluates frame i at (i + 0.5) / 24 seconds. Evaluate animation curves at 24t − 0.5 for that pass and at i for the character pass. For motion blur, agree on the exposure samples too.

## A quick failure test

At UHD, try a point moving right by eight foreground units per frame, at depth 1300. A view down negative Z puts the center at (1920, 1080). This synthetic example isolates time from camera motion.

~~~python
from math import radians, tan

focal = 1080 / tan(radians(24.8 / 2))

def x(frame, units):
    return 1920 + focal * (8 * frame * units) / (1300 * units)

i = 24
t = (i + 0.5) / 24
assert abs(x(24*t - 0.5, 0.01) - x(i, 1)) < 1e-8
print(round(x(24*t, 0.01) - x(i, 1), 2))
~~~

For the moving camera, compare normalized clip coordinates from Monument’s central view-projection matrix with the second program’s uploaded camera basis and eye. Convert both to top-left pixel coordinates. Test the hub, the top ornament and Wick’s moving body over all 504 frames. The largest Euclidean difference in 1,512 comparisons was under 0.002 UHD pixel. Advancing only Wick’s position by half a frame in the second calculation raised the maximum to 28.14 pixels. This tests analytic registration. It cannot certify shadows, antialiasing or the final compressed pixels.

## Stage the discovery

Use clicks on 46, 92, 213, 269, 304 and 339. Use flashes on 139, 184, 230, 269, 304 and 339. On a solo cue turn one hand through 46% of a quarter-turn over seven frames, settle to 39%, then return to zero by frame 29 relative to the cue. On a shared cue advance each by one third of a quarter-turn and hold. The boat reveal is keyed after the last pair. The four solo attempts let the viewer identify the separate causes. The slightly mistimed exchange on 213 and 230 gives them a chance to guess the rule before the pair do.

**Next test.** Keep the repeated failures and remove the sound. Ask a viewer to predict the next successful movement before frame 269. If they only notice the relationship after the boat appears, try a longer pause between the mismatched cues.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/7fa369ac9d25683d0f55add4d05e868fca768adf/bridge/tide-clock.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

When did you first expect the hands to hold?
