# r9 -> r10
* Major refactor to ES modules
* Deprecate `gulp` in favor of `rollup`
* Internalize icon assets and deprecate `panolens-offline` versions
* `three.js` is now optional to include
* Use `PANOLENS.Vector3(X,Y,Z)` to replace `THREE.Vector3(X,Y,Z)`
* Deprecate `SpriteText`, `Tile`, `TileGroup`, `BendModifier` and `Bmfont`
* Replace image based reticle to be geometry based reticle
* Constant variables are uppercase. `PANOLENS.Controls` becomes `PANOLENS.CONTROLS` and `PANOLENS.Modes` becomes `PANOLENS.MODES`