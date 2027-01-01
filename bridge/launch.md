# Generative Closure Laboratory · Teach the launch, measure the landing

Can a small network place lettering when a renderer already knows how to move particles?

Supply a raster target. Estimate the initial launch for a specified trajectory, integrate on the GPU and read the actual positions back before the zoom. Across 161,280 particles the linear estimate missed by 84.13 pixels RMS. A 4,737-parameter inverse model brought that to 1.84. Strong numerical alternatives remained competitive. The lettering was supplied, so the test measures landing accuracy.

**Try to beat the model.** In a matched 963-parameter optical experiment, raw directions gave 0.10513 RMS, cosine and refractive index gave 0.00767, and a model learning a correction to a known relation gave 0.000148. The exact Fresnel equations were faster and more accurate here. Rotate the inputs together and test unfamiliar material pairs. Rankings changed with the material combinations.

**Account for the rest.** Eight films used 8,271 distinct trainable values. At four bytes each that is 33,084 bytes. The archive with headers occupied 42,202 bytes. Fonts, target rasters, shaders, normalization, integration, layouts and the runtime supply much of what the viewer sees. A 337-parameter controller could preview new lettering in a browser. It did not contain the film renderer.

Compare every exposure against the baseline. A promising sampling result reversed when we expanded beyond sparsely sampled frames. [A companion test](shared-cut.md) asks when an exact calculation wins.

---

[Original edition](https://github.com/LAWofEPOCH/animation-workshop/blob/1166297da63f36b60b6224814ac789344097186f/bridge/launch.md) · [Continue the inquiry](https://github.com/LAWofEPOCH/animation-workshop/discussions/6) · [Start a discussion](https://github.com/LAWofEPOCH/animation-workshop/discussions/new/choose)
