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