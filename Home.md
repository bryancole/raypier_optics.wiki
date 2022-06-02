Welcome to the raypier_optics wiki!

# Current Development Work

These are notes for my own benefit, to remind me what I am/was/ working on

## Bezier Patches

Got the basic Bezier patch evaluation and visualisation working. The make these tracable, the first step is to make a coarse mesh evalusation
as a structured grid. This can be traced using an OBB-tree to get an approximate intersection. Then use Newton-Raphson to iterate to accurate intersection.

## Multicore Tracing

I've done a bunch of work to make the tracing operation for a given RayCollection (or GaussletCollection) 100% GIL-free and able to run in
parallel over multiple cores. However... have done some major rework to make this possible, the results were ... quite unspectacular. The 
speed-up was slight (a few % maybe). I have not decided whether to merge the work or not. 

I think the main problem is that the tracing speed bottleneck is memory bandwidth, not CPU bandwidth.

## Method-of-moments physical optics propagation

I haven't started on this yet. A still thinking about it. For my work, I often need to simulate long wavelengths. The Gausslets system requires breaking a beam into near-paraxial beamlets. This requires beam diameters many wavelengths across (~100 or more) for good results.
I want to work with apertures only a few wavelengths across. Gausslets turn out to be not so useful. I think I need to develop a beam-propagation based on method-of-monents (~similar to Huygens Wavelets) to propagate fields from one surface to the next. It would be a sequential "trace" but that's ok.

