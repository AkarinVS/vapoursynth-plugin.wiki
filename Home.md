Welcome to the vapoursynth-plugin wiki!

This plugin contains the following filters/functions:
- `Version()`: outputs the version info, capabilities of each filter, etc.
- [Expr](Expr): enhanced `std.Expr` replacement.
- [DLISR](DLISR): Deep-learning based Image Super Resolution filter, requires NVidia RTX GPU.
- [DLVFX](DLVFX): Deep-learning based Video Effects filter, requires NVidia RTX GPU. Of particular interest is its `op=0` mode, which is a highly effective h264 compression artefact removal filter.
- [Cambi](CAMBI): Netflix's CAMBI banding detector (see their blog post *[CAMBI, a banding artifact detector](https://netflixtechblog.com/cambi-a-banding-artifact-detector-96777ae12fe2)*). Compared to [VapourSynth-VMAF](https://github.com/HomeOfVapourSynthEvolution/VapourSynth-VMAF), this filter is online and exposes internal c-score maps.