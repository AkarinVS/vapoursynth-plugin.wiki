# DLVFX

DLVFX is part of the NVidia VFX SDK, and requires RTX GPUs.

`akarin.DLVFX(clip clip, int op[, float scale=1, float strength=0])`

There are three operation modes:
- `op=0`: artefact reduction. `int strength` controls the strength, use 0 or 1.
- `op=1`: super resolution, `scale>1` controls the scale factor. `int strength` controls the enhancement strength.
- `op=2`: denoising. `float strength` controls the strength. (Not working yet.)

Only 32-bit floating point RGB clips are supported for now.

This filter requires appropriate [Video Effects library (v0.6 beta)](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-sdk/resources/) to be instaled. (This library is too large to be bundled with the plugin.)
This filter also requires RTX-capable Nvidia GPU to run.