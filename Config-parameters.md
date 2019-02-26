## Default map

**box_layers**

An array of ol.layer.Group objects, which is used to group layers into topics. Each box layer must contain layers property which is an array of ol.layer.Layer objects similar to default_layers config property. Name of the group is contained in "title" property and path to icon image can be provided in "img" property.

**default_layers**

Array of layers which are OpenLayers layers and are not part of a layer group or "box" layer. The can contain extra parameters not specified in OL api such as "path", "show_in_manager", "base", "position", etc. Example: new ol.layer.Tile({
    title: "Ilida plastics kg/ha per year",
    source: new ol.source.TileWMS({
        url: 'http://gis.lesprojekt.cz/cgi-bin/mapserv?map=/home/dima/maps/ilida/ilida.map',
        params: {
            LAYERS: 'ilida_cultivation_plastics',
            INFO_FORMAT: undefined,
            FORMAT: "image/png",
            ABSTRACT: "Plastic waste in Ilida municipality"
        },
        crossOrigin: "anonymous"
    }),
    path: 'Ilida Thematic Data',
    base: false,
    visible: true,
    opacity: 0.8
})

**default_view**

Openlayers view which specifies default map center, projection, zoom etc. Example: new ol.View({
    center: ol.proj.transform([17.474129, 52.574000], 'EPSG:4326', 'EPSG:3857'), //Latitude longitude    to Spherical Mercator
    zoom: 4,
    units: "m"
})

## Layer manager

**layer_order**

1 for ascending order, -1 for descending. Layers are ordered by position in the layer array (default_layers config option).

**open_lm_after_comp_loaded**

Set to true to open layer manager when map composition is loaded

## Cesium 3D maps
**cesiumAccessToken**

Access token for cesium. Register for it here https://cesium.com/ion/assets/

**cesiumAnimation**

Boolean property to specify if cesium should animate 3D objects

**cesiumBase**

Directory of cesium library. Example: ./node_modules/cesium/Build/Cesium/

**cesiumBingKey**

API key for bing maps used as Cesium base layer. See: https://www.bingmapsportal.com/

**cesiumdDebugShowFramesPerSecond**

Boolean property to turn on or off FPS counter which is used for performance benchmarking.

**cesiumInfoBox**

Boolean property to specify weather to show get feature info results in Cesiums interface.

**cesiumShadows**

Boolean property to specify weather to sho shadows for objects and terrain.

**cesiumTime**

Cesium.JulianDate class object which specifies default time value to set Cesiums viewer.clockViewModel.currentTime to. See: https://cesiumjs.org/Cesium/Build/Documentation/JulianDate.html

**cesiumTimeline**

Boolean parameter to turn on and off Cesiums timeline

**creditContainer**

optional Element | String The DOM element or ID that will contain the CreditDisplay. If not specified, the credits are added to the bottom of the widget itself.

**createWorldTerrainOptions**

optional Object. If no terrain_provider config parameter is present, then createWorldTerrainOptions object is used in Cesium.createWorldTerrain function to create terrain layer. See: https://cesiumjs.org/Cesium/Build/Documentation/createWorldTerrain.html

**imageryProvider**

Cesium.ImageryProvider object.	optional. The imagery provider to use instead of default bing maps. This value is only valid if Cesiums options.baseLayerPicker is set to false. See: https://cesiumjs.org/Cesium/Build/Documentation/ImageryProvider.html

**terrain_provider**

optional Object. This is passed to viewer.terrainProvider configuration option. See: https://cesiumjs.org/Cesium/Build/Documentation/Viewer.html and https://cesiumjs.org/Cesium/Build/Documentation/TerrainProvider.html . Example: ew Cesium.CesiumTerrainProvider({
        url : Cesium.IonResource.fromAssetId(3956),
        requestVertexNormals : true
    })

**terrain_providers**

optional Array of TerrainProvider objects between which user will be able to choose in layer manager. See terrain_provider config option.

**terrainExaggeration**

Number	optional A scalar used to exaggerate the terrain. Default value is 1.0. Note that terrain exaggeration will not modify any other primitive as they are positioned relative to the ellipsoid.

## Status manager and Compositions catalogue

advanced_form

comp_keywords

compositions_catalogue_url

hostname

hostname.default

hostname.default.url

hostname.compositions_catalogue

hostname.status_manager

hostname.status_manager.url

hostname.user.url

hostname.user.type

hostname.user.editable

hostnames

project_name

status_manager_url

## Datasources 

connectTypes

datasources

dsPaging

dss_disallow_add

## GUI

createExtraMenu

design

draggable_windows

infopanel_template

layout_template

overlay_template

right_panel_template

sidenav_template

toolbar_template

## Sharing

permalinkLocation

permalinkLocation.origin

permalinkLocation.pathname

shortenUrl

social_hashtag

## Senslog

senslog_url

user_name

## Other

crossfilterable_layers

paths

queryPoint

query.multi

search_provider

wirecloud_data_consumer
