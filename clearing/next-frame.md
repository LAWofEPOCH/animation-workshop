# Living Portrait · What does the next frame need?

Could a director revise five seconds without keeping the previous 120 rendered frames? We kept source artwork, masks, geometry, patches and timing. Moving the second blink from frame 34 to 28 needed a signed offset of −6. A byte described that edit. The retained scene was considerably larger.

We compared a compact rebuild against a full-source rebuild for each direction. Both ran at 24 fps. The question was which frames changed relative to the original, then whether the two routes agreed.

| Direction | Changed frames out of 120 |
|---|---:|
| Soften blink timing from 75/157 ms to 96/219 ms | 9 |
| Delay smile, gaze and turn ten frames while preserving the blink clock | 92 |
| Restrict the glance to the eyelids and reduce the far eye's excursion | 23 |
| Catch the smile, dropping its amount from 54% to 10% before recovery | 32 |
| Combine the four | 95 |

The combined footprint overlaps. Adding the four counts would bill for more frames than the shot contains.

**Reproduce the reasoning.** Render the original and each direction from a clean state. Hash every frame before encoding. Compare the changed-index sets and separately compare the two rebuild routes. Across the five pairs all 600 native RGB comparisons, 600 enlarged comparisons and five encoded file comparisons matched.

Both routes shared code. They could reproduce the same visible mistake. The [hair study](hair.md) is a good reason to keep a separate viewing test.

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/1166297da63f36b60b6224814ac789344097186f/clearing/next-frame.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/4) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
