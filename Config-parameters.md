To configure hslayers-ng based map project, various configuration options can be used. They have to be specified either in the main application file (usually app.component.ts's constructor) using this.hsConfig.update(...) method.

_Example:_
```
constructor(private hsConfig: HsConfig) {
this.hsConfig.update({
    terrain_provider: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
    terrain_providers: [{
        title: 'EU-DEM',
        url: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
        active: true
    }],
    default_layers: [
        ...
```

Or in the hslayersNgConfig(ol) function in case of the "simple" application.

_Example:_
```
function hslayersNgConfig(ol) {
  return {
    terrain_provider: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
    terrain_providers: [{
        title: 'EU-DEM',
        url: 'https://assets.agi.com/stk-terrain/v1/tilesets/world/tiles',
        active: true
    }],
    default_layers: [
        ...
```

The following page describes all the configuration options grouped by theme.

## Map
### `box_layers`

_Type:_ `Array<ol.Group>`

_Description:_ An array of ol.layer.Group objects, which is used to group layers into topics. Each box layer must contain layers property which is an array of ol.layer.Layer objects similar to default_layers config property. Name of the group is contained in "title" property and path to icon image can be provided in "img" property.

### `default_layers`

_Type:_ `Array<Layer<Source>>`

_Description:_ Array of layers which are OpenLayers layers and are not part of a layer group or "box" layer. They can contain extra parameters not specified in OL API such as "path", "show_in_manager", "base", "position", etc. Example:

_Example:_
```
new ol.layer.Tile({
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
```

### `default_view`

_Type:_ `ol.View`

_Description:_ OpenLayers view which specifies default map center, projection, zoom etc.

_Example:_
```
new ol.View({
    center: ol.proj.transform([17.474129, 52.574000], 'EPSG:4326', 'EPSG:3857'), //Latitude longitude    to Spherical Mercator
    zoom: 4,
    units: "m"
})
```

### `mapControls`

_Type:_ `Boolean`

_Description:_ Override list of OpenLayers controls to use on the map.

### `saveMapStateOnReload`

_Type:_ `Boolean`

_Description:_ When set to true, the list of current map layers is saved into the browser's localStorage once the application is closed so they can be restored after the reload. Default: true

### `zoomWithModifierKeyOnly`

_Version added: 1.12.0_

_Type:_ `Boolean`

_OPTIONAL_

_Description:_ 
- true: map will zoom on scroll event only if platform modifier key is also pressed. This key is CTRL on Windows or Linux and META key on macOS, respectively. Useful for page-wide maps incorporated in a singe-page design.
- false: default. No additional key is required. Map zooms on sole mouse-scroll event.

## Layer Manager
### `timeDisplayFormat`

_Type:_ `String`

_Description:_ Specifies time display format for layer manager time-aware WMS layers.

### `layerTooltipDelay`

_Type:_ `Number`

_Description:_ Sets a delay for tooltip closing

### `clusteringDistance`

_Type:_ `Number`

_Description:_ Minimum distance in pixels between clusters

### `pathExclusivity`

_Type:_ `Boolean`

_Description:_ Determines behavior of exclusive layers (layer.exclusive = true) visibility. If set to true, only layers with same path are affected by exclusivity

### `open_lm_after_comp_loaded`

_Type:_ `Boolean`

_Description:_ Set to true to open layer manager when map composition is loaded.

### `reverseLayerList`

_Type:_ `Boolean`

_Description:_ Display layer manager layers in reverse order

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

_Type:_ `Array<TerrainProvider>`

_OPTIONAL_

_Description:_ Objects between which user will be able to choose in layer manager. See terrain_provider config option.

### `newTerrainProviderOptions`

_OPTIONAL_

_Description:_ Specifies new terrain provider options for cesium map.

### `terrainExaggeration`

_Type:_ `Number`

_OPTIONAL_

_Description:_ A scalar used to exaggerate the terrain. Default value is 1.0. Note that terrain exaggeration will not modify any other primitive as they are positioned relative to the ellipsoid.

## Status Manager and Compositions Catalogue
### `comp_keywords`

_DEPRECATED_

_REMOVED_

_Type:_ `Boolean`

_Description:_ Show drop-down for filtering of compositions based on keywords.

### `compositions_catalogue_url`

_DEPRECATED_

_REMOVED_

_Type:_ `String`

_Description:_ URL of compositions catalogue. Example: https://atlas.kraj-lbc.cz/php/metadata/csw/index.php

### `advancedForm`

_Type:_ `Boolean`

_Description:_ Specifies if advanced save map form should be created.

### `hostname`

_Type:_ `Object`

_Description:_ Used to build GUI where the user can change the source for compositions catalogue or add his own.

### `hostname.default`

_Type:_ `Object`

_Description:_ Default endpoint of the application if multiple endpoints are available (for compositions catalogue, etc.)

### `hostname.default.url`

_Type:_ `String`

_Description:_ Fully qualified domain name part of the URL used as the remote endpoint.

### `hostname.compositions_catalogue`

_DEPRECATED_

_REMOVED_

_Type:_ `String`

_Description:_ URL of compositions catalogue. Example: https://atlas.kraj-lbc.cz/php/metadata/csw/index.php

### `hostname.status_manager`

_Type:_ `Object`

### `hostname.status_manager.url`

_Type:_ `String`

_Description:_ URL or path of status manager. Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used.

### `hostname.user.url`

_Type:_ `String`

### `hostname.user.type`

_DEPRECATED_

_REMOVED_

_Type:_ `String`

_Description:_ The type of the hostname (denoting for which purposes it should be used) – e.g. compositions_catalogue (for compositions catalogue), status_manager (for status manages), default (fallback for the previous two), user (overriding the defaults).

### `hostname.user.editable`

_DEPRECATED_

_REMOVED_

_Type:_ `Boolean`

_Description:_ Should be able to delete or change this hostname object from the list of hostnames.

### `project_name`

_Type:_ `String`

_Description:_ Variable of project name which is used as a project GET parameter queries to status manager when loading compositions list and making updates and deletes.

### `status_manager_url`

_Type:_ `String`

_Description:_ URL or path of status manager. Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used.

## Datasources
### `allowAddExternalDatasets`

_Version added: 1.14.0_

_DEPRECATED_

_REMOVED_ since 6.1.0.

_Type:_ `Boolean`

_Description:_ Setting which allows adding of user provided WMS, vector file or other data to map. It is used to control display of OWS panel in addLayers module. Previously, this used to be set using Core.singleDatasources property which is now deprecated.

_Default:_ `true`

### `connectTypes`

_Description:_ Array of possible dataset url types in dataset/url panel.

_Default:_ `['wms', 'wmts', 'wfs', 'kml', 'gpx', 'geojson', 'arcgis']`.

### `uploadTypes`

_Type:_ `Array<String>`

_Description:_ Possible dataset file types in dataset/file panel.

_Default:_ `['kml', 'gpx', 'geojson', 'shp']`.

### `datasources`

_Type:_ `Array<Object>`

_Description:_ Datasource catalogues which are used in Datasource browser panel.

_Example:_
```
[
     {
        title: "Layman",
        url: `${window.location.protocol}//${window.location.hostname}/layman/client`,
        user: 'browser',
        type: "layman",
        liferayProtocol: 'http'
    },
    {
        title: "Datasets",
        url: "http://otn-dev.intrasoft-intl.com/otnServices-1.0/platform/ckanservices/datasets",
        language: 'eng',
        type: "ckan",
        download: true,
        paging: {itemsPerPage: 10}
    }, {
        title: "Services",
        url: "http://cat.ccss.cz/csw/",
        language: 'eng',
        type: "micka",
        code_list_url: 'http://www.whatstheplan.eu/php/metadata/util/codelists.php?_dc=1440156028103&language=eng&page=1&start=0&limit=25&filter=%5B%7B%22property%22%3A%22label%22%7D%5D'
    }, {
        title: "Hub layers",
        url: "http://opentnet.eu/php/metadata/csw/",
        language: 'eng',
        type: "micka",
        code_list_url: 'http://opentnet.eu/php/metadata/util/codelists.php?_dc=1440156028103&language=eng&page=1&start=0&limit=25&filter=%5B%7B%22property%22%3A%22label%22%7D%5D'
    }
]
```

### `dsPaging`

_DEPRECATED_ since 1.15.2.

_REMOVED_ since 2.5.0.

_Description:_ Use datasource endpoints paging.itemsPerPage property.
How many items to display in dataset list.

### `dss_disallow_add`

_DEPRECATED_

_REMOVED_

_Type:_ `Boolean`

_Description:_ Specify if datasets must not be allowed to be added to map.

## Feature table
### `layersInFeatureTable`

_Type:_ `Array<VectorLayer<VectorSource<Geometry>>>`

_Description:_ Layers used in the feature table panel (undefined by default).


## Search
### `searchProvider`

_Type:_ `String | Function | Object`

_Description:_ For adding additional geo-data search providers

### `geonamesUser`

_Type:_ `String`

_Description:_ Geonames API username

### `search_provider`

_Type:_ `String`

_Description:_ Specify which search provider should be used. Can contain values: 'sdi4apps_openapi', 'geonames'.

## GUI
### `assetsPath`

_Type:_ `String`

_Description:_ Configures assets location

_Example:_ For simple apps use `assetsPath: 'https://unpkg.com/hslayers-ng-app@3.1.0/assets/`' or alike (replace 3.1.0 with the actual version of HSL you are using)

In discontinued HSLayers-NG versions 1 and 2 this was set via:
` window.HSL_PATH + 'assets',`

### `componentsEnabled`

_Version added: 1.15.0_

_Type:_ `Object`

_Description:_ Allows to display/hide individual GUI components.

_Example:_
```
{
    guiOverlay: true, //all GUI components at once
    sidebar: true, //REMOVED in 3.0. REPLACED BY sidebarPosition: 'invisible' //sidebar with UI panels. Visible panels can be set with panelsEnabled object
    toolbar: true, //all toolbars at once: draw, search and measure
    drawToolbar: true, //toolbar to draw/edit features
    searchToolbar: true, //toolbar with search field
    measureToolbar: true, //toolbar to measure distances/areas
    geolocationButton: true, //button which allows to geolocate the user and optionally follow his/her position
    defaultViewButton: true, //button to zoom and pan to an initial extent
    mapControls: true //buttons to zoom in/out and the scale
    basemapGallery: false //Move basemaps list into separate GUI component located in the map
}
```

### `createExtraMenu`

_REMOVED in 3.0_

_Type:_ `Function`

_Description:_ Manipulates sidebar items and creates extra menu items by using AngularJS $compile function.

_Example:_
```
function ($compile, $scope, element) {
    $scope.uploadClicked = function () {
        alert("UPLOAD!")
    }
    var el = angular.element("<li class=\"sidebar-item\" ng-click=\"uploadClicked()\" ><a href=\"#\"><span class=\"menu-icon glyphicon icon-cloudupload\"></span><span class=\"sidebar-item-title\">Upload</span></a></li>");
    element.find('ul').append(el);
    $compile(el)($scope);
}
```

### `design`

_Type:_ `String`

_EXPERIMENTAL_

_REMOVED_

_Description:_ ! Set this to 'md' to use Material Design instead of Bootstrap.

### `mapInteractionsEnabled`

### `pureMap`

_Type:_ `Boolean`

_Description:_ Hide all GUI elements leaving only the map itself. This is a shorthand for `componentsEnabled.guiOverlay: false` and `mapInteractionsEnabled: false`.

### `theme`

_DEPRECATED, replaced by SASS variables. See [Styles](https://github.com/hslayers/hslayers-ng/wiki/Styles)._

_Version added: 1.13.0_

_Type:_ `String`

_Description:_ Set the application style theme

_Example:_
```
theme: 'dark'
```

### `draggable_windows`

_REMOVED_

_Type:_ `Boolean`

_Description:_ Specify if panels can be dragged out of side-panel.

### `locationButtonVisible`

_REMOVED in 3.0_.

_Type:_ `Boolean`

_Description:_ Use `componentsEnabled.geolocationButton` parameter instead.

### `importCss`

_DEPRECATED_

_REMOVED_

_Type:_ `Boolean`

_Description:_ Specify if import css files (openlayers.css, bootstrap.min.css, icon fonts).
Set this to false for webpack usage where css is imported/required specifically outside hsl.

_Default:_ `true`

### `panelWidths`

_Type:_ `Object`

_Description:_ Dictionary for overriding of side-panel widths for each of the main components. 

_Example:_
```
{
    compositions: 500
}
```

### `panelsEnabled`

_Type:_ `Object`

_Description:_ Dictionary for overriding panel visibility. 

_Default:_
```
{
    composition_browser: true,
    toolbar: false,
    mobile_settings: false,
    draw: false,
    datasource_selector: true,
    layermanager: true,
    legend: true,
    info: true,
    print: true,
    routing: false,
    saveMap: true,
    language: true,
    permalink: true,
    feature_crossfilter: true,
    feature_table: true,
    compositionLoadingProgress: false,
    tracking: false
}
```

### `sizeMode`

_Type:_ `String`

_Description:_ Possible values: 'fullscreen', 'container'.

_Default:_ 'fullscreen'.

### `sidebarPosition`

_Type:_ `String`

_OPTIONAL_

_Description:_ One of 'left', 'right' or 'invisible'.

_Default:_ `right`

### `sidebarToggleable`

_Type:_ `Boolean`

_OPTIONAL_

_Description:_ Enable sidebar function to open/close sidebar (if false sidebar panel cannot be opened/closed through GUI)

_Default:_ `true`

### `sidebarClosed`

_Version added: 1.12.0_

_Type:_ `Boolean`

_Description:_ Specify whether sidebar should be opened or closed on startup

### `useIsolatedBootstrap`

_DEPRECATED_

_REMOVED_

_Description:_ Load bootstrap CSS from node_modules/bootstrap/dist/css/bootstrap.isolated.css , which can be generated using ```npm explore hslayers-ng -- npm run isolate-bootstrap``` if hslayers-ng is dependency of your app or ```npm run isolate-bootstrap``` if you have cloned hslayers-ng repo directly. See [[Bootstrap isolation]].

## Sharing
### `permalinkLocation`

_Type:_ `Object`

_Description:_ Specifies parameters for generation of shareable link of the map.

### `permalinkLocation.origin`

_Type:_ `String`

_Description:_ Domain name of URL where parmalink points to.

### `permalinkLocation.pathname`

_Type:_ `String`

_Description:_ Path name of application on the server which permalink points to.

### `shortenUrl`

_Type:_ `Function`

_Description:_ By default tinyurl is used, but user provided function in config.shortenUrl can be used.

_Example:_
```
function(url) {
    return new Promise(function(resolve, reject){
        $http.get("http://tinyurl.com/api-create.php?url=" + url, {
            longUrl: url
        }).then(function(response) {
            resolve(response.data);
        }, function(err) {
            reject()
        })
    })
}
```

### `social_hashtag`

_Type:_ `String`

_Description:_ Hashtag or any other text to append to title generated for sharing in social networks.

## Senslog
### `senslog`

_Type:_ `Object`

_Description:_ Object containing senslog configuration.

_Example:_
```
{
    url: 'http://foodie.lesprojekt.cz:8080',
    user_id: 6, //Needed for senslogOT
    group: 'test', //Needed for MapLogOT
    user: 'test' //Needed for MapLogOT
}
```

## Other

### `openQueryPanelOnDrawEnd`

_Type:_ `Boolean`

_Description:_ Specifies if query panel should be opened when finished drawing.

### `crossfilterable_layers`

_DEPRECATED_

_REMOVED_

_Type:_ `Array<Object>`

_Description:_ Layers to be crossfilterable. Each element is an object which contains layer indexes and feature property to group/count the features. 

_Example:_
```
[{
    layer_ix: 1,
    attributes: ["http://gis.zcu.cz/poi#category_osm"]
}]
```

### `defaultDrawLayerPath`

_Version added: 1.14.0_

_Type:_ `String`

_Description:_ Default layer path (container) for newly added drawing layers.

### `preserveLastSketchPoint`

_Version added: 2.4.0_

_Type:_ `Boolean`

_Description:_ Determines whether the last point of drawn (sketch) feature should be preserved or not. If yes, minimum of 3 saved vertices are necessary to finish drawing of polygon (2 otherwise)

### `popUpDisplay`

_Version added: 1.23.0_

_Type:_ `String`

_Description:_ When the feature pop-ups should be displayed.
* 'hover' - whenever mouse hovers the feature
* 'click' - when user clicks on the feature
* 'none' - no pop-ups ever.

_Default:_ `'none'`

### `queryPoint`

_Type:_ `String`

_Description:_ How to display point clicked on the map. Possible values are: 'hidden', 'notWithin'

### `query`

_Type:_ `Object`

_Description:_ Object for setting query options

### `query.multi`

_Type:_ `Boolean`

_Description:_ Allow selecting and displaying info about multiple vector layer features.

_Default:_ `false`

### `useProxy`

_Type:_ `Boolean`

_Description:_ Whether to use proxy or not. Might be useful in Cordova apps, where proxying is not needed.

_Default:_ `true`

### `proxyPrefix`

_Type:_ `String`

_Description:_ Url to use for proxy in which case url=... parameter is added to the get request.
If other proxy service is used non-encoded url will be added directly to the proxyPrefix specified e.g. "/proxy/https://www.google.com" in case of "/proxy/"

_Default:_ `/cgi-bin/hsproxy.cgi?`

### `inlineLegend`

_Type:_ `Boolean`

_Description:_ When set to false the legend is not displayed in layer editor.

_Default:_ `false`

### `translationOverrides`

_Version added: 2.5.0_

_Type:_ `Object`

_Description:_

_Example:_
```
translationOverrides: {
    "lv": {
      "open": "atvērt",
      "SENSORS": {
        "Humidity": "Mitrums",
        "Radiation": "Radiāciju",

```

### `language`

_Version added: 2.5.0_

_Type:_ `String`

_Description:_ Used for setting application language on load. 

_Example:_
```
language: "en",
```

### `enabledLanguages`

_Version added: 3.1.0_

_Type:_ `String`

_Description:_ Used for setting available languages for the application, that can later be switched to inside the "Change language" panel.

_Example:_
```
enabledLanguages: "lv, cs",
```
***
