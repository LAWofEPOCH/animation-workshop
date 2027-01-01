# Living Portrait · When the nose becomes the outline

At profile, a patch of cheek disappears. Assigning that patch a new position can leave a second cheek behind. The goal was to keep the approved [Notice turn](notice.md) and the sitter's original appearance as visibility changed.

We used seven views. In the three surrounding profile we measured 18 corresponding heights, separating the cheek tangent from the outer silhouette. Let the strip between them narrow to zero. Use signed distance from the boundary to decide what remains visible. Preserve the nose and lip texture on their own surfaces. Register the iris, lashes and nose root before exchanging views.

**Two failures worth reproducing.** A strand carried dark window color onto the cheek. Bounding the texture lookup between strand and cheek tangent stopped that contamination. A broad eye transition doubled the lashes around frame 61. Narrowing that exchange helped. A single blend duration for the whole face had forced incompatible compromises.

**Check the evidence.** On frames 56–67, rows 214–281, record the rightmost opaque pixel per row. The peak absolute second difference fell from 8 to 6 source pixels per frame squared. This tracks the outline, which can change anatomical owner. In a separate decoded crop the mean absolute luminance step fell from 18.59 to 14.11 at frame 61 and 19.11 to 12.35 at 65. Frames 63 and 64 got worse.

Inspect every intermediate view with the shutter disabled, then restore exposure and watch at speed. A lower peak alone cannot tell you whether a nostril slipped or detail was lost. [The finishing pass](hair.md) used different clocks for different regions.

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/1166297da63f36b60b6224814ac789344097186f/clearing/profile.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/4) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
