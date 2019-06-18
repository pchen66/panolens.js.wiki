# r11 -> r12
* Remove `scale.x = -1` for all panoramas, meaning no more hacks around objects that need to be flipped on the X axis. To be compatible with existing `infospot`, it can be achieved by inverting the `z` value in certain simpler scenarios.
![migration from r11->r12](https://i.imgur.com/Mjks4zT.png)
* Refactor geometry and material of all panoramas for internal creation
  * Deprecate `SphereBufferGeometry` in favor of `BoxBufferGeometry`
  * Deprecate `MeshBasicMaterial` in favor of `ShaderMaterial` in some panorama
* Introduce `StereoImagePanorama` and `StereoVideoPanorama` to support stereo input

# r10 -> r11
* Add unit tests and code coverage
* `VideoPanorama.playVideo()` handles promise success and error state
* Deprecate `video` element with `src` attribute in favor of `source` element

# r9 -> r10
* Major refactor to ES modules
* Deprecate `gulp` in favor of `rollup`
* Internalize icon assets and deprecate `panolens-offline` versions
* Deprecate `SpriteText`, `Tile`, `TileGroup`, `BendModifier` and `Bmfont`
* Replace image based reticle to be geometry based reticle
* Constant variables are uppercase. `PANOLENS.Controls` becomes `PANOLENS.CONTROLS` and `PANOLENS.Modes` becomes `PANOLENS.MODES`
* Deprecate `PANOLENS.Utils`