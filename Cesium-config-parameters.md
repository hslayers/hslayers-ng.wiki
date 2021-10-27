## Cesium 3D Maps
### `cesiumAccessToken`

_Type:_ `String`

_Description:_ Access token for Cesium. Register for it here: https://cesium.com/ion/assets/

### `cesiumAnimation`

_Type:_ `Boolean`

_Description:_ Should Cesium animate 3D objects.

### `cesiumBase`

_Type:_ `String`

_Description:_ Directory of Cesium library. Example: ./node_modules/cesium/Build/Cesium/

### `cesiumBingKey`

_Type:_ `String`

_Description:_ API key for Bing maps used as Cesium base layer. See: https://www.bingmapsportal.com/

### `cesiumDebugShowFramesPerSecond`

_Type:_ `Boolean`

_Description:_ Turn on or off FPS counter which is used for performance benchmarking.

### `cesiumInfoBox`

_Type:_ `Boolean`

_Description:_ Show 'get feature info' results in Cesium interface.

### `cesiumShadows`

_Type:_ `Boolean`

_Description:_ Show shadows for objects and terrain.

### `cesiumTime`

_Type:_ `Cesium.JulianDate`

_Description:_ Cesium.JulianDate class object which specifies default time value to set Cesium viewer.clockViewModel.currentTime to. See: https://cesiumjs.org/Cesium/Build/Documentation/JulianDate.html

### `cesiumTimeline`

_Type:_ `Boolean`

_Description:_ Turn on or off Cesium timeline.

### `creditContainer`

_Type:_ `Element | String`

_OPTIONAL_ 

_Description:_ The DOM element or ID that will contain the CreditDisplay. If not specified, the credits are added to the bottom of the widget itself.

### `createWorldTerrainOptions`

_Type:_ `Object`

_OPTIONAL_

_Description:_ If no terrain_provider config parameter is present, then createWorldTerrainOptions object is used in Cesium.createWorldTerrain function to create terrain layer. See: https://cesiumjs.org/Cesium/Build/Documentation/createWorldTerrain.html

### `imageryProvider`

_Type:_ `Cesium.ImageryProvider`

_OPTIONAL_

_Description:_ Cesium.ImageryProvider object. The imagery provider to use instead of default Bing maps. This value is only valid if Cesium's options.baseLayerPicker is set to false. See: https://cesiumjs.org/Cesium/Build/Documentation/ImageryProvider.html

### `terrain_provider`

_Type:_ `Object`

_OPTIONAL_

_Description:_ This is passed to viewer.terrainProvider configuration option. See: https://cesiumjs.org/Cesium/Build/Documentation/Viewer.html and https://cesiumjs.org/Cesium/Build/Documentation/TerrainProvider.html.

_Example:_
```
new Cesium.CesiumTerrainProvider({
        url : Cesium.IonResource.fromAssetId(3956),
        requestVertexNormals : true
    })
```

### `terrain_providers`

_Type:_ `Array<Object>`

_OPTIONAL_

_Description:_ Objects between which user will be able to choose in layer manager. See terrain_provider config option.

### `newTerrainProviderOptions`

_OPTIONAL_

_Description:_ Specifies new terrain provider options for cesium map.

### `terrainExaggeration`

_Type:_ `Number`

_OPTIONAL_

_Description:_ A scalar used to exaggerate the terrain. Default value is 1.0. Note that terrain exaggeration will not modify any other primitive as they are positioned relative to the ellipsoid.