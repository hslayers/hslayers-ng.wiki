To configure hslayers-ng based map project, various configuration options can be used. They have to be specified either in the main application file (usually app.component.ts's constructor) using this.hsConfig.update(...) method:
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

Or in the hslayersNgConfig(ol) function in case of the "simple" application:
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

_Type:_ `Array<any>`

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

### cesiumAccessToken

_Description:_ Access token for Cesium. Register for it here: https://cesium.com/ion/assets/

### cesiumAnimation

_Description:_ Boolean property to specify if Cesium should animate 3D objects.

### cesiumBase

_Description:_ Directory of Cesium library. Example: ./node_modules/cesium/Build/Cesium/

### cesiumBingKey

_Description:_ API key for Bing maps used as Cesium base layer. See: https://www.bingmapsportal.com/

### cesiumDebugShowFramesPerSecond

_Description:_ Boolean property to turn on or off FPS counter which is used for performance benchmarking.

### cesiumInfoBox

_Description:_ Boolean property to specify whether to show 'get feature info' results in Cesium interface.

### cesiumShadows

_Description:_ Boolean property to specify whether to show shadows for objects and terrain.

### cesiumTime

_Description:_ Cesium.JulianDate class object which specifies default time value to set Cesium viewer.clockViewModel.currentTime to. See: https://cesiumjs.org/Cesium/Build/Documentation/JulianDate.html

### cesiumTimeline

_Description:_ Boolean parameter to turn on or off Cesium timeline.

### creditContainer

_OPTIONAL_ 
_Description:_ Element | String The DOM element or ID that will contain the CreditDisplay. If not specified, the credits are added to the bottom of the widget itself.

### createWorldTerrainOptions

_OPTIONAL_
_Description:_ If no terrain_provider config parameter is present, then createWorldTerrainOptions object is used in Cesium.createWorldTerrain function to create terrain layer. See: https://cesiumjs.org/Cesium/Build/Documentation/createWorldTerrain.html

### imageryProvider

_OPTIONAL_
_Description:_ Cesium.ImageryProvider object. The imagery provider to use instead of default Bing maps. This value is only valid if Cesium's options.baseLayerPicker is set to false. See: https://cesiumjs.org/Cesium/Build/Documentation/ImageryProvider.html

### terrain_provider

_OPTIONAL_ Object
_Description:_ This is passed to viewer.terrainProvider configuration option. See: https://cesiumjs.org/Cesium/Build/Documentation/Viewer.html and https://cesiumjs.org/Cesium/Build/Documentation/TerrainProvider.html . Example:
```
new Cesium.CesiumTerrainProvider({
        url : Cesium.IonResource.fromAssetId(3956),
        requestVertexNormals : true
    })
```

### terrain_providers

_OPTIONAL_
_Description:_ Array of TerrainProvider objects between which user will be able to choose in layer manager. See terrain_provider config option.

### terrainExaggeration

_OPTIONAL_ Number
_Description:_ A scalar used to exaggerate the terrain. Default value is 1.0. Note that terrain exaggeration will not modify any other primitive as they are positioned relative to the ellipsoid.

## Status Manager and Compositions Catalogue

### advanced_form

_Description:_ Boolean parameter to use advanced form of status creator to save compositions.

### comp_keywords

_Description:_ Boolean parameter to show drop-down for filtering of compositions based on keywords.

### compositions_catalogue_url

_Description:_ String URL of compositions catalogue. Example: https://atlas.kraj-lbc.cz/php/metadata/csw/index.php

### hostname

_Description:_ Object used to build GUI where the user can change the source for compositions catalogue or add his own.

### hostname.default

_Description:_ Object default endpoint of the application if multiple endpoints are available (for compositions catalogue, etc.)

### hostname.default.url

_Description:_ String, Fully qualified domain name part of the URL used as the remote endpoint.

### hostname.compositions_catalogue

_Description:_ String URL of compositions catalogue. Example: https://atlas.kraj-lbc.cz/php/metadata/csw/index.php

### hostname.status_manager

### hostname.status_manager.url

_Description:_ URL or path of status manager. Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used.

### hostname.user.url

### hostname.user.type

_Description:_ String, the type of the hostname (denoting for which purposes it should be used) – e.g. compositions_catalogue (for compositions catalogue), status_manager (for status manages), default (fallback for the previous two), user (overriding the defaults).

### hostname.user.editable

_Description:_ Boolean parameter denoting whether the user should be able to delete or change this hostname object from the list of hostnames.

### hostnames

### project_name

_Description:_ String variable of project name which is used as a project GET parameter queries to status manager when loading compositions list and making updates and deletes.

### status_manager_url

_Description:_ URL or path of status manager. Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used.

## Datasources

### allowAddExternalDatasets

_Version added: 1.14.0_

_Description:_ Boolean. Default: true. Setting which allows adding of user provided WMS, vector file or other data to map. It is used to control display of OWS panel in addLayers module. Previously, this used to be set using Core.singleDatasources property which is now deprecated.

### connectTypes

_Description:_ Array of possible dataset url types in dataset/url panel. Default value is 

`['wms', 'wmts', 'wfs', 'kml', 'gpx', 'geojson', 'arcgis']`.

### uploadTypes

_Description:_ Array of possible dataset file types in dataset/file panel. Default value is 

`['kml', 'gpx', 'geojson', 'shp']`.

### datasources

_Description:_ Array of datasource catalogues which are used in Datasource browser panel. Example:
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

### dsPaging

_DEPRECATED_ since 1.15.2.
_Description:_ Use datasource endpoints paging.itemsPerPage property.
How many items to display in dataset list.

_REMOVED_ since 2.5.0.
### dss_disallow_add

_Description:_ Boolean parameter to specify, that datasets must not be allowed to be added to map.

## Feature table

### layersInFeatureTable

_Description:_ Array of layers used in the feature table panel (undefined by default).

## GUI
### assetsPath

_Description:_ string. Configures assets location

For simple apps use `assetsPath: 'https://unpkg.com/hslayers-ng-app@3.1.0/assets/`' or alike (replace 3.1.0 with the actual version of HSL you are using)

In discontinued HSLayers-NG versions 1 and 2 this was set via:
` window.HSL_PATH + 'assets',`

### componentsEnabled

_Version added: 1.15.0_

_Description:_ Object. Allows to display/hide individual GUI components.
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

### createExtraMenu

_REMOVED in 3.0_

_Description:_ A function which manipulates sidebar items and creates extra menu items by using AngularJS $compile function. Example:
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

### design

_Description:_ EXPERIMENTAL! String. Set this to 'md' to use Material Design instead of Bootstrap.

### mapInteractionsEnabled

### pureMap

_Description:_ Hide all GUI elements leaving only the map itself. This is a shorthand for `componentsEnabled.guiOverlay: false` and `mapInteractionsEnabled: false`.

### theme

_DEPRECATED, replaced by SASS variables. See [Styles](https://github.com/hslayers/hslayers-ng/wiki/Styles)._

_Version added: 1.13.0_

_Description:_ Object. In case of Bootstrap design there is a possibility to define custom style of some components (only sidebar at the moment).

```
{
    sidebar: {
        background:'your-color',
        itemColor: 'your-color',
        activeItemColor: 'your-color'
    }
}
```

### draggable_windows

_Description:_ Boolean parameter to specify if panels can be dragged out of side-panel.

### locationButtonVisible

_REMOVED in 3.0_.

_Description:_ This parameter was removed. Use `componentsEnabled.geolocationButton` parameter instead.

### importCss

_DEPRECATED_

_Description:_ Boolean. True by default to specify if import css files (openlayers.css, bootstrap.min.css, icon fonts).
Set this to false for webpack usage where css is imported/required specifically outside hsl.

### panelWidths

_Description:_ Dictionary for overriding of side-panel widths for each of the main components. Example:
```
{
    compositions: 500
}
```

### panelsEnabled

_Description:_ Dictionary for overriding panel visibility. Only some panels are visible by default:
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

### sizeMode

_Description:_ Possible values: 'fullscreen', 'container'. Default 'fullscreen'.

### sidebarPosition

_OPTIONAL_
_Description:_ String One of 'left', 'right' (default) or 'invisible'.

### sidebarClosed

_Version added: 1.12.0_

_Description:_ Boolean Parameter to specify whether sidebar should be opened or closed on startup

### useIsolatedBootstrap

_DEPRECATED_

_Description:_ Load bootstrap CSS from node_modules/bootstrap/dist/css/bootstrap.isolated.css , which can be generated using ```npm explore hslayers-ng -- npm run isolate-bootstrap``` if hslayers-ng is dependency of your app or ```npm run isolate-bootstrap``` if you have cloned hslayers-ng repo directly. See [[Bootstrap isolation]].

## Sharing

### `permalinkLocation: Object`

_Description:_ Object which specifies parameters for generation of shareable link of the map.

### `permalinkLocation.origin: String`

_Description:_ Domain name of URL where parmalink points to.

### `permalinkLocation.pathname: String`

_Description:_ Path name of application on the server which permalink points to.

### shortenUrl

_Description:_ By default tinyurl is used, but user provided function in config.shortenUrl can be used. Example:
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

### social_hashtag

_Description:_ String. Hashtag or any other text to append to title generated for sharing in social networks.

## Senslog

### senslog

_Description:_ Object containing senslog configuration.
Example:
```
{
    url: 'http://foodie.lesprojekt.cz:8080',
    user_id: 6, //Needed for senslogOT
    group: 'test', //Needed for MapLogOT
    user: 'test' //Needed for MapLogOT
}
```

## Other

### crossfilterable_layers

_DEPRECATED_
_Description:_ Array of layers to be crossfilterable. Each element is an object which contains layer indexes and feature property to group/count the features. Example:
```
[{
    layer_ix: 1,
    attributes: ["http://gis.zcu.cz/poi#category_osm"]
}]
```

### defaultDrawLayerPath

_Version added: 1.14.0_

_Description:_ Default layer path (container) for newly added drawing layers.

### preserveLastSketchPoint

_Version added: 2.4.0_

_Description:_ Determines whether the last point of drawn (sketch) feature should be preserved or not. If yes, minimum of 3 saved vertices are necessary to finish drawing of polygon (2 otherwise)

### popUpDisplay

_Version added: 1.23.0_

_Description:_ String. When the feature pop-ups should be displayed.
* 'hover' - whenever mouse hovers the feature
* 'click' - when user clicks on the feature
* 'none' - no pop-ups ever. Default

### queryPoint

_Description:_ How to display point clicked on the map. Possible values are: 'hidden', 'notWithin'

### query.multi

_Description:_ Boolean. Allow selecting and displaying info about multiple vector layer features.

### search_provider

_Description:_ String to specify which search provider should be used. Can contain values: 'sdi4apps_openapi', 'geonames'.

### useProxy

_Description:_ Boolean. Whether to use proxy or not. Might be useful in Cordova apps, where proxying is not needed. Default: true

### proxyPrefix

_Description:_ url to use for proxy. By default it's "/cgi-bin/hsproxy.cgi?", in which case url=... parameter is added to the get request.
If other proxy service is used non-encoded url will be added directly to the proxyPrefix specified e.g. "/proxy/https://www.google.com" in case of "/proxy/"

### inlineLegend

_Description:_ When set to false the legend is not displayed in layer editor. Default: false

### translationOverrides

_Version added: 2.5.0_

_Description:_ Works like so:
```
translationOverrides: {
    "lv": {
      "open": "atvērt",
      "SENSORS": {
        "Humidity": "Mitrums",
        "Radiation": "Radiāciju",

```

### language

_Version added: 2.5.0_

_Description:_ Used for setting application language on load. 
Example:
```
language: "en",
```

### enabledLanguages

_Version added: 3.1.0_

_Description:_ String. Used for setting available languages for the application, that can later be switched to inside the "Change language" panel.
Example:
```
enabledLanguages: "lv, cs",
```