# Hold the room still

Watch the brass behind a turning head. If it bends, perfecting the expression will never fix the shot.

In [the earlier detail study](the-smallest-detail.md), the camera followed a feature across a change of scale. Here the camera stays fixed. Can we follow the same piece of the room even when the actor hides it for a moment?

## What failed

A portrait and its background shared a deformation field. Smoothing the motion and protecting a window reduced the visible jumps. The edges near the shoulder still moved. A small test rectangle at the window could pass while the molding elsewhere bent.

## Change the test

Give the room its own empty plate. Render the moving subject separately with alpha. Our geometry study used [USC ICT FaceKit Light](https://github.com/USC-ICT/ICT-FaceKit) in Blender. Any independent foreground will do.

1. Lock the camera, exposure and background. Disable cast shadows, reflections, grain and global processing for this pass.
2. Save the empty reference at the exact output size and in the same color space as the composite.
3. Composite the subject. Keep each frame’s final alpha, including filtered edges. Encode a lossless RGB copy and decode it again.
4. For each frame, compare every RGB triplet where that frame’s foreground alpha is zero against the empty reference. Count a pixel once if any channel differs.

Use the current frame’s mask. Permanently excluding every pixel the subject ever covered would miss exactly the strip of wall that reappears as the head turns.

## Result

Frames 1–168 at 24 fps, 1920 × 1080. The decoded test had zero changed pixels outside the current foreground. Inspect frames 83–118 as the cheek takes over the silhouette. A separate viewing copy adds a contact shadow and uses lossy compression.

This checks registration. A stiff or unconvincing head could pass. Next, move the camera and compare each frame to an actor-free render from that same camera pose. Check moving shadows separately.

---

**[Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6)** · [Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/e7a703bf47c54c373726b34e71bf0fb37271e3a8/bridge/hold-the-room.md) · [Start your own discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)

What appeared behind your actor when they moved?
