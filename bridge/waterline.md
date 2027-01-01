# Let the waterline cross the lens

Follow a glass ball as it sinks. At the halfway point we want to see sunset above the line and deep blue below it, both passing through the same ball. A thin amber inclusion in the glass gives the eye a landmark.

[Hold the room still](hold-the-room.md) asked what should stay attached when part of the image moves. Here the inclusion belongs to the ball. The boundary between air and water belongs to the surface near the camera. They cross the frame at different speeds.

## A control that failed

Keep the ray origins, camera, water height field, lighting, particles and ball motion fixed. Select the initial medium of every primary scene ray from the height of the camera center. The entire background changes in one frame. In a moving shot that looks like a cut.

## Make a virtual dome

For a small substitute scene, put mean water at z = 0 and use a ball of radius 0.86 about four units ahead. Aim horizontally. Lower the camera from z = 0.20 to -0.21 over 1.15 seconds centered on 3.575 seconds. Add a low traveling wave if desired. A flat plane works for the first test.

For each normalized viewing direction, start the ray 0.53 units forward from the eye along that direction. Compare the height at this point with the water height at its own horizontal coordinates. Start in water when the point is lower. Use the same ray origin in the control and change only the medium test.

Trace the nearest positive intersection with the ball or surface. On entering the water use the air to water index ratio 1/1.333. On leaving use 1.333 and reflect when transmission is impossible. For a ball straddling the water, sample the surrounding medium again at the far glass intersection. A ray can enter glass from air and leave it in water.

## Check the transition

In the full moving shot, render one sample per pixel at 640 by 360, frames 90 to 120 inclusive, zero-based at 30 fps. Use uncompressed 8-bit display RGB converted to signed floats. Average the absolute difference between successive pictures over all pixels and channels. Also put frames 102, 105, 108 and 111 side by side.

| Initial medium test | Peak change | Frame reached | Median change |
| --- | ---: | ---: | ---: |
| Eye height | 102.19 | 108 | 5.83 |
| Dome point | 12.74 | 114 | 7.69 |

The peak fell while the median rose. The change spread over several frames. In the second strip the sky and underwater field share the image as the boundary moves up through the amber. The numbers describe this camera move, not a universal smoothness target.

The dome skips anything between the eye and its shell. A large radius can clip a nearby bubble. This approximation also omits the housing material and wet film. Next halve the radius at identical speed and check how many frames still show both environments. Keep a small object close to the lens as a clipping witness.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/dd854925ed07affe012e824eecc13f7b1fe48483/bridge/waterline.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
