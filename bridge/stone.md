# Ashen Bridge · Every frame changed, yet the visibility survived

We changed just the stone RGB multipliers from (1, 1, 1) to (0.64, 0.83, 1.15) in Ashen Bridge 0.1.0rc6. Could another process reuse geometry preparation and ambient visibility? The old pictures were of no use as finished frames.

**Predict before rendering.** The tint touched 124,632 vertex rows. The visibility bake consumed ordered positions, normals and selected caster positions. Those inputs and settings stayed fixed. The opaque array included the changed colors. A fingerprint of that whole array would throw away usable work. A fingerprint of geometry alone would approve stale colors if applied to the picture.

**Test.** Render an unchanged control, a completely fresh tint and two tint paths reusing different stages. Every frame was drawn again. Tint changed 119,528,051 pixel positions over 240 frames. Frame 143 alone changed at 1,324,986 positions. Both reuse routes matched the fresh revision across 497,664,000 decoded RGB pixels per comparison. Corresponding PNGs were byte-identical.

Repeat with a moved caster or a changed normal. A cache that still accepts incompatible bake inputs fails even if a particular camera misses the difference. Record the device, ordering, stage settings and input streams. This result covers the tested tint. [The portrait](../clearing/next-frame.md) asks the related question with an editable performance.

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/1166297da63f36b60b6224814ac789344097186f/bridge/stone.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
