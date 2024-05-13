To configure an hslayers-ng project with a Cesium 3D map, an extra configuration must be specified similarly like for a simple hslayers-ng base map project. Either in the main application file (usually app.component.ts's constructor) using this.hsCesiumConfig.update(...) method.

_Example:_
```
constructor(private hsCesiumConfig: HsCesiumConfig) {
this.hsCesiumConfig.update({
    terrainLayers: [{
        title: 'Cesium World Terrain',
        url: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
        active: true
    }],
```

Or in the hslayersCesiumConfig() function in case of the "simple" application.

_Example:_
```
function hslayersCesiumConfig() {
  return {
    terrainLayers: [{
        title: 'Cesium World Terrain',
        url: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
        active: true
    }],
```

## Cesium 3D Maps

| Property | Type | Mandatory | Default Value | Description            | Example |
| :-----   | :-:  | :--------:| :-----------: | :--------------------- | :------ |
|<h5>`cesiumAccessToken`</h5>|String|true||Access token for Cesium. Register for it here: https://cesium.com/ion/assets/.|
|<h5>`cesiumAnimation`</h5>|Boolean|false|false|Should Cesium animate 3D objects.|
|<h5>`cesiumBase`</h5>|String|true||Directory of Cesium library. Example: ./node_modules/cesium/Build/Cesium/.|
|<h5>`cesiumBaseLayerPicker`</h5>|Boolean|false|false|Show Base Layer Picker widget. Usually LayerManager takes over its functionality. |
|<h5>`cesiumBingKey`</h5>|String|true||API key for Bing maps used as Cesium base layer. See: https://www.bingmapsportal.com/.|
|<h5>`cesiumDebugShowFramesPerSecond`</h5>|Boolean|false|false|Turn on or off FPS counter which is used for performance benchmarking.|
|<h5>`cesiumFullscreenButton`</h5>|Boolean|false|true|Show full screen button.|
|<h5>`cesiumGeocoder`</h5>|Boolean or an array of [GeocoderService](https://cesium.com/learn/cesiumjs/ref-doc/GeocoderService.html)s|false|false|Can be used to display Cesium's geocoder widget instead of (or in addition to) hslayers' search toolbar|
|<h5>`cesiumInfoBox`</h5>|Boolean|false|false|Show 'get feature info' results in Cesium interface.|
|<h5>`cesiumShadows`</h5>|Number|false|0|Show shadows for objects and terrain. Values match the enum https://cesium.com/learn/cesiumjs/ref-doc/global.html?classFilter=shadow#ShadowMode|
|<h5>`cesiumTime`</h5>|Cesium.JulianDate|false||<details><summary class="span">Cesium.JulianDate class object which specifies default time value...</summary> to set Cesium viewer.clockViewModel.currentTime to. See: https://cesiumjs.org/Cesium/Build/Documentation/JulianDate.html.</details>|
|<h5>`cesiumTimeline`</h5>|Boolean|false||Turn on or off Cesium timeline.|
|<h5>`creditContainer`</h5>|Element &#124; String|false||<details><summary class="span">The DOM element or ID that will contain the CreditDisplay...</summary> If not specified, the credits are added to the bottom of the widget itself.</details>|
|<h5>`imageryProvider`</h5>|Cesium.ImageryProvider|false||<details><summary class="span">The imagery provider to use instead of default Bing maps.</summary> This value is only valid if Cesium's options.baseLayerPicker is set to false. See: https://cesiumjs.org/Cesium/Build/Documentation/ImageryProvider.html.</details>|
|<h5>`terrainLayers`</h5>|Array&#60;[Terrain Layer](#Terrain-layer-type)&#62;|false||<details><summary class="span">Terrains between which user will be able to choose in layer manager...</summary> The config object must have structure as in the example at the top of the page. Supported terrain formats are CesiumTerrainProvider ([QunatizedMesh](https://github.com/CesiumGS/quantized-mesh) or [HeightMap](https://github.com/CesiumGS/cesium/wiki/heightmap-1.0)) and ArcGISTiledElevationTerrainProvider (esriImageServiceDataTypeElevation).</details> |
|<h5>`verticalExaggeration`</h5>|Number|false|1.0|<details><summary class="span">A scalar used to exaggerate the terrain and 3D tiles...</summary> Default value is 1.0. Note that vertical exaggeration will not modify other primitives as they are positioned relative to the ellipsoid.</details>|

### _Terrain layer type_
```{
  title?: string;
  url: string;
  active?: boolean;
  visible?: boolean;
  options?: CesiumTerrainProvider.ConstructorOptions;
  type?: 'terrain';
};
```
also see [CesiumTerrainProvider.ConstructorOptions](https://cesium.com/learn/cesiumjs/ref-doc/CesiumTerrainProvider.html#.ConstructorOptions)

### _terrainProvider example_
```
new Cesium.CesiumTerrainProvider({
        url : Cesium.IonResource.fromAssetId(3956),
        requestVertexNormals : true
    })
```