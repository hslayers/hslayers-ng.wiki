To configure an hslayers-ng project with a cesium 3D map, an extra configuration must be specified similarly like for a simple hslayers-ng base map project. Either in the main application file (usually app.component.ts's constructor) using this.hsCesiumConfig.update(...) method.

_Example:_
```
constructor(private hsCesiumConfig: HsCesiumConfig) {
this.hsCesiumConfig.update({
    terrain_provider: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
    terrain_providers: [{
        title: 'EU-DEM',
        url: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
        active: true
    }],
```

Or in the hslayersCesiumConfig() function in case of the "simple" application.

_Example:_
```
function hslayersCesiumConfig() {
  return {
    terrain_provider: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
    terrain_providers: [{
        title: 'EU-DEM',
        url: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
        active: true
    }],
```

## Cesium 3D Maps

| Property | Type | Manditory | Default Value | Description            | Example |
| :-----   | :-:  | :--------:| :-----------: | :--------------------- | :------ |
|<h5>`cesiumAccessToken`</h5>|String|true||Access token for Cesium. Register for it here: https://cesium.com/ion/assets/.|
|<h5>`cesiumAnimation`</h5>|Boolean|true||Should Cesium animate 3D objects.|
|<h5>`cesiumBase`</h5>|String|true||Directory of Cesium library. Example: ./node_modules/cesium/Build/Cesium/.|
|<h5>`cesiumBingKey`</h5>|String|true||API key for Bing maps used as Cesium base layer. See: https://www.bingmapsportal.com/.|
|<h5>`cesiumDebugShowFramesPerSecond`</h5>|Boolean|true||Turn on or off FPS counter which is used for performance benchmarking.|
|<h5>`cesiumInfoBox`</h5>|Boolean|true||Show 'get feature info' results in Cesium interface.|
|<h5>`cesiumShadows`</h5>|Boolean|true||Show shadows for objects and terrain.|
|<h5>`cesiumTime`</h5>|Cesium.JulianDate|true||<details><summary class="span">Cesium.JulianDate class object which specifies default time value...</summary> to set Cesium viewer.clockViewModel.currentTime to. See: https://cesiumjs.org/Cesium/Build/Documentation/JulianDate.html.</details>|
|<h5>`cesiumTimeline`</h5>|Boolean|true||Turn on or off Cesium timeline.|
|<h5>`creditContainer`</h5>|Element &#124; String|false||<details><summary class="span">The DOM element or ID that will contain the CreditDisplay...</summary> If not specified, the credits are added to the bottom of the widget itself.</details>|
|<h5>`createWorldTerrainOptions`</h5>|Object|false||<details><summary class="span">If no terrain_provider config parameter is present...</summary>, then createWorldTerrainOptions object is used in Cesium.createWorldTerrain function to create terrain layer. See: https://cesiumjs.org/Cesium/Build/Documentation/createWorldTerrain.html.</details>|
|<h5>`imageryProvider`</h5>|Cesium.ImageryProvider|false||<details><summary class="span">The imagery provider to use instead of default Bing maps.</summary> This value is only valid if Cesium's options.baseLayerPicker is set to false. See: https://cesiumjs.org/Cesium/Build/Documentation/ImageryProvider.html.</details>|
|<h5>`terrain_provider`</h5>|Object|false||<details><summary class="span">This is passed to viewer.terrainProvider configuration option...</summary> See: https://cesiumjs.org/Cesium/Build/Documentation/Viewer.html and https://cesiumjs.org/Cesium/Build/Documentation/TerrainProvider.html.</details>|[Example](#terrain_provider-example)|
|<h5>`terrain_providers`</h5>|Array&#60;Object&#62;|false||Objects between which user will be able to choose in layer manager. See terrain_provider config option.|
|<h5>`newTerrainProviderOptions`</h5>||false||Specifies new terrain provider options for cesium map.|
|<h5>`terrainExaggeration`</h5>|Number|false||<details><summary class="span">A scalar used to exaggerate the terrain...</summary> Default value is 1.0. Note that terrain exaggeration will not modify any other primitive as they are positioned relative to the ellipsoid.</details>|

### _terrain_provider example:_
```
new Cesium.CesiumTerrainProvider({
        url : Cesium.IonResource.fromAssetId(3956),
        requestVertexNormals : true
    })
```