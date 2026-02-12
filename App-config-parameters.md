To configure hslayers-ng based map project, various configuration options can be used. They have to be specified either in the main application file (usually app.component.ts's constructor) using this.hsConfig.update(...) method.

You can find the TS typings in the [HsConfigObject type](https://github.com/hslayers/hslayers-ng/blob/develop/projects/hslayers/config/config.service.ts#L30).

_Example:_

```
constructor(private hsConfig: HsConfig) {
this.hsConfig.update({
    default_layers: [
        ...
```

Or in the hslayersNgConfig(ol) function in case of the "simple" application.

_Example:_

```
function hslayersNgConfig(ol) {
  return {
    default_layers: [
        ...
```

The following page describes all the configuration options grouped by theme.

## Datasources

| Property                                      |         Type          | Mandatory |                                                     Default Value                                                     | Description                                                                                                                                                                                                                                                                                                                           |     Deprecated     | Removed in | Example                         |
| :-------------------------------------------- | :-------------------: | :-------: | :-------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------: | :--------: | :------------------------------ |
| <h5><del>`allowAddExternalDatasets`</de></h5> |        Boolean        |   false   |                                                        `true`                                                         | <details><summary markdown="span">Setting which allows adding of user provided WMS...</summary> vector file or other data to map. It is used to control display of OWS panel in addLayers module. Previously, this used to be set using Core.singleDatasources property which is now deprecated. ( _Version added: 1.14.0_)</details> |        yes         |   6.1.0    |
| <h5>`connectTypes`</h5>                       | Array&#60;String&#62; |   false   | <details><summary markdown="span">show</summary>`['wms', 'wmts', 'wfs', 'kml', 'gpx', 'geojson', 'arcgis']`</details> | Array of possible dataset url types in dataset/url panel.                                                                                                                                                                                                                                                                             |
| <h5>`datasources`</h5>                        | Array&#60;Object&#62; |   false   |                                                                                                                       | Datasource catalogues which are used in Datasource browser panel.                                                                                                                                                                                                                                                                     |                    |            | [Example](#Datasources-example) |
| <h5><del>`dsPaging`</del></h5>                |        Number         |   false   |                                                                                                                       | <details><summary markdown="span">Use datasource endpoints paging.itemsPerPage property...</summary> How many items to display in dataset list.</details>                                                                                                                                                                             | yes, since 1.15.2. |   2.5.0    |
| <h5><del>`dss_disallow_add`</del></h5>        |        Boolean        |   false   |                                                                                                                       | Specify if datasets must not be allowed to be added to map.                                                                                                                                                                                                                                                                           |        yes         |    yes     |
| <h5>`uploadTypes`</h5>                        | Array&#60;String&#62; |   false   |             <details><summary markdown="span">show</summary>`['kml', 'gpx', 'geojson', 'shp']`</details>              | Possible dataset file types in dataset/file panel.                                                                                                                                                                                                                                                                                    |

### _Datasources example:_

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
        title: "Services",
        url: "http://cat.ccss.cz/csw/",
        language: 'eng',
        type: "micka",
        code_list_url: 'http://www.whatstheplan.eu/php/metadata/util/codelists.php?
       _dc=1440156028103&language=eng&page=1&start=0&limit=25&filter=%5B%7B%22property%22%3A%22label%22%7D%5D'
    },
    {
        title: "Hub layers",
        url: "http://opentnet.eu/php/metadata/csw/",
        language: 'eng',
        type: "micka",
        code_list_url: 'http://opentnet.eu/php/metadata/util/codelists.php?
        _dc=1440156028103&language=eng&page=1&start=0&limit=25&filter=%5B%7B%22property%22%3A%22label%22%7D%5D'
    }
]
```

## Feature table

| Property                        |                     Type                     | Mandatory | Default Value | Description                                                                                                             | Deprecated | Removed | Example |
| :------------------------------ | :------------------------------------------: | :-------: | :-----------: | :---------------------------------------------------------------------------------------------------------------------- | :--------: | :-----: | :------ |
| <h5>`layersInFeatureTable`</h5> | Array&#60;VectorLayer<VectorSource&#62;&#62; |   false   |               | <details><summary markdown="span">Layers used in... </summary>the feature table panel (undefined by default).</details> |

## Map

| Property                           |                 Type                 | Mandatory | Default Value | Description                                                                                                                                                                                                                                                                                                                                                                                                             | Deprecated | Removed | Example                                               |
| :--------------------------------- | :----------------------------------: | :-------: | :-----------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------: | :-----: | :---------------------------------------------------- |
| <h5>`box_layers`</h5>              |       Array&#60;ol.Group&#62;        |   false   |               | <details><summary markdown="span">An array of ol.layer.Group objects... </summary> used to group layers into topics. Each box layer must contain layers property which is an array of ol.layer.Layer objects similar to default_layers config property. Name of the group is contained in "title" property and path to icon image can be provided in "img" property.</details>                                          |
| <h5>`default_view`</h5>            |               ol.View                |   true    |               | OpenLayers view which specifies default map center, projection, zoom etc.                                                                                                                                                                                                                                                                                                                                               |            |         | [Example](#default-view-example)                      |
| <h5>`default_layers`</h5>          | Array&#60;Layer&#60;Source&#62;&#62; |   true    |               | <details><summary markdown="span">Array of layers which...</summary> are OpenLayers layers and are not part of a layer group or "box" layer. They can contain extra parameters not specified in OL API such as "path", "show_in_manager", "base", "position", etc.</details>                                                                                                                                            |            |         | [Example](#default-layers-example)                    |
| <h5>`defaultComposition`</h5>      |                string                |   false   |               | Layers which should be added to the map on init                                                                                                                                                                                                                                                                                                                                                                         |            |         | ht<span>tps://compo.url/rest/workspaces/user/maps/map |
| <h5>`base_layers`</h5>             |   [Base layers](#base-layers-type)   |   false   |               | Set composition as a source for baselayers                                                                                                                                                                                                                                                                                                                                                                              |            |         | [Example](#base-layers-example)                       |
| <h5>`mapInteractionsEnabled`</h5>  |               Boolean                |   false   |    `true`     | Enable map interactions, such as, double click zoom, keyboard zoom, pinch rotate, and more                                                                                                                                                                                                                                                                                                                              |
| <h5>`saveMapStateOnReload`</h5>    |               Boolean                |   false   |    `true`     | <details><summary markdown="span">When set to true...</summary>, the list of current map layers is saved into the browser's localStorage once the application is closed so they can be restored after the reload.</details>                                                                                                                                                                                             |
| <h5>`zoomWithModifierKeyOnly`</h5> |               Boolean                |   false   |    `false`    | <details><summary markdown="span">Description...</summary> - true: map will zoom on scroll event only if platform modifier key is also pressed. This key is CTRL on Windows or Linux and META key on macOS, respectively. Useful for page-wide maps incorporated in a singe-page design.<br> - false: default. No additional key is required. Map zooms on sole mouse-scroll event.( _Version added: 1.14.0_)</details> |

### _Default view example:_

```
new ol.View({
    center: ol.proj.transform([17.474129, 52.574000], 'EPSG:4326', 'EPSG:3857'), //Latitude longitude    to Spherical Mercator
    zoom: 4,
    units: "m"
})
```

### _Default layers example:_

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

### _Base layers type:_

```
baseLayers: {
    url: string; //Composition url
    default: string; //Layer name of visible basemap
}
```

### _Base layers example:_

```
baseLayers: {
    url: 'https://hub.lesprojekt.cz/rest/workspaces/leitnerfilip/maps/corine_layerorder/file',
    default: 'CORINE Land Cover 2006',
}
```

## Map Swipe

| Property                   |             Type              | Mandatory | Default Value | Description                           | Deprecated | Removed | Example                               |
| :------------------------- | :---------------------------: | :-------: | :-----------: | :------------------------------------ | :--------: | :-----: | :------------------------------------ |
| <h5>`mapSwipeOptions`</h5> | [Options](#Map-swipe-options) |   false   |               | Map swipe config object.              |            |         | [Example](#Map-swipe-options-example) |
| <h5>`orientation`</h5>     |            String             |   false   | `'vertical'`  | Initial map swipe slider orientation. |

### _Map swipe options:_

```
MapSwipeOptions = {
  orientation?: 'vertical' | 'horizontal';
};
```

### _Map swipe options example:_

```
mapSwipeOptions: {
        orientation: 'vertical',
      },
```

## Layer Manager

| Property                             |  Type   | Mandatory |  Default Value   | Description                                                                                                                                                                                                   | Deprecated | Removed | Example |
| :----------------------------------- | :-----: | :-------: | :--------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------: | :-----: | :------ |
| <h5>`clusteringDistance`</h5>        | Number  |   false   |       `40`       | Minimum distance in pixels between clusters.                                                                                                                                                                  |
| <h5>`layerTooltipDelay`</h5>         | Number  |   false   |       `0`        | Sets a delay for tooltip closing.                                                                                                                                                                             |
| <h5>`open_lm_after_comp_loaded`</h5> | Boolean |   false   |                  | Set to true to open layer manager when map composition is loaded.                                                                                                                                             |
| <h5>`pathExclusivity`</h5>           | Boolean |   false   |      `true`      | <details><summary markdown="span">Determines behavior of exclusive layers...</summary> (layer.exclusive = true) visibility. If set to true, only layers with same path are affected by exclusivity.</details> |
| <h5>`reverseLayerList`</h5>          | Boolean |   false   | `true` since 8.0 | Display layer manager layers in reverse order.                                                                                                                                                                |
| <h5>`timeDisplayFormat`</h5>         | String  |   false   |                  | Specifies time display format for layer manager time-aware WMS layers.                                                                                                                                        |

## Share Service and Compositions Catalogue

| Property                                              |  Type   | Mandatory | Default Value | Description                                                                                                                                                                                                                                                                                                 | Deprecated | Removed | Example |
| :---------------------------------------------------- | :-----: | :-------: | :-----------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------: | :-----: | :------ |
| <h5>`advancedForm`</h5>                               | Boolean |   false   |    `false`    | Specifies if advanced save map form should be created.                                                                                                                                                                                                                                                      |
| <h5><del>`comp_keywords`</del></h5>                   | Boolean |   false   |               | Show drop-down for filtering of compositions based on keywords.                                                                                                                                                                                                                                             |    yes     |   yes   |
| <h5><del>`compositions_catalogue_url`</del></h5>      | String  |   false   |               | <details><summary markdown="span">URL of compositions catalogue...</summary> Example: https://atlas.kraj-lbc.cz/php/metadata/csw/index.php. Use `datasources` param instead.</details>                                                                                                                      |    yes     |   yes   |
| <h5>`hostname`</h5>                                   | Object  |   false   |               | <details><summary markdown="span">Used to build GUI...</summary> where the user can change the source for compositions catalogue or add his own.</details>                                                                                                                                                  |
| <h5>`hostname.default`</h5>                           | Object  |   false   |               | <details><summary markdown="span">Default endpoint of the application...</summary> if multiple endpoints are available (for compositions catalogue, etc.).</details>                                                                                                                                        |
| <h5>`hostname.default.url`</h5>                       | String  |   true    |               | Fully qualified domain name part of the URL used as the remote endpoint.                                                                                                                                                                                                                                    |
| <h5><del>`hostname.compositions_catalogue`</del></h5> | String  |   false   |               | <details><summary markdown="span">URL of compositions catalogue...</summary> Example: https://atlas.kraj-lbc.cz/php/metadata/csw/index.php. Use `datasources` param instead.</details>                                                                                                                      |    yes     |   yes   |
| <h5><del>`hostname.status_manager`</del></h5>         | Object  |   false   |               | Replaced by `hostname.shareService`                                                                                                                                                                                                                                                                         |    yes     |  12.0   |
| <h5><del>`hostname.status_manager.url`</del></h5>     | String  |   true    |               | <details><summary markdown="span">URL or path of status manager...</summary> Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used. Replaced by `hostname.shareService.url`</details>                                                                        |    yes     |  12.0   |
| <h5>`hostname.shareService`</h5>                      | Object  |   false   |
| <h5>`hostname.shareService.url`</h5>                  | String  |   true    |               | <details><summary markdown="span">URL or path to share service...</summary> Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used.</details>                                                                                                                 |
| <h5>`hostname.user.url`</h5>                          | String  |   false   |
| <h5><del>`hostname.user.type`</del></h5>              | String  |   false   |               | <details><summary markdown="span">The type of the hostname...</summary> (denoting for which purposes it should be used) – e.g. compositions_catalogue (for compositions catalogue), status_manager (for status manages), default (fallback for the previous two), user (overriding the defaults).</details> |    yes     |   yes   |
| <h5><del>`hostname.user.editable`</del></h5>          | Boolean |   false   |               | <details><summary markdown="span">Should be able to delete...</summary> or change this hostname object from the list of hostnames.</details>                                                                                                                                                                |    yes     |   yes   |
| <h5>`project_name`</h5>                               | String  |   false   |               | <details><summary markdown="span">Variable of project name...</summary> which is used as a project GET parameter queries to status manager when loading compositions list and making updates and deletes.</details>                                                                                         |
| <h5><del>`status_manager_url`</del></h5>              | String  |   false   |               | <details><summary markdown="span">URL or path of status manager...</summary> Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used. Replaced by `shareServiceUrl`</details>                                                                                  |    yes     |  12.0   |
| <h5>`shareServiceUrl`</h5>                            | String  |   false   |               | <details><summary markdown="span">URL or path to share service...</summary> Usually it is on the same server and then '/wwwlibs/statusmanager2/index.php' or similar can be used.</details>                                                                                                                 |

## GUI

| Property                                    |   Type   | Mandatory |           Default Value           | Description                                                                                                                                                                                                                                                                                                                                                                      |                                                                         Deprecated                                                                          | Removed in | Example                               |
| :------------------------------------------ | :------: | :-------: | :-------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------: | :------------------------------------ |
| <h5>`assetsPath`</h5>                       |  String  |   true    |                                   | Configures assets location.                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                             |            | [Example](#assetsPath-example)        |
| <h5>`componentsEnabled`</h5>                |  Object  |   false   |                                   | Allows to display/hide individual GUI components. Also possible to control order of tools in toolbar. (_Version added: 1.15.0_)                                                                                                                                                                                                                                                  |                                                                                                                                                             |            | [Example](#componentsEnabled-example) |
| <h5><del>`createExtraMenu`</del></h5>       | Function |   false   |                                   | Manipulated sidebar items and created extra menu items by using AngularJS $compile function.                                                                                                                                                                                                                                                                                     |                                                                                                                                                             |    3.0     |                                       |
| <h5><del>`design`</del></h5>                |  String  |   false   |                                   | Value 'md' used to switch to Material Design instead of Bootstrap.                                                                                                                                                                                                                                                                                                               |                                                                                                                                                             |    3.0     |
| <h5><del>`draggable_windows`</del></h5>     | Boolean  |   false   |                                   | Specify if panels can be dragged out of side-panel.                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                             |    yes     |
| <h5><del>`importCss`</del></h5>             | Boolean  |   false   |              `true`               | <details><summary markdown="span">Specify if import css files...</summary> (openlayers.css, bootstrap.min.css, icon fonts). Set this to false for webpack usage where css is imported/required specifically outside HSL.</details>                                                                                                                                               |                                                                             yes                                                                             |    yes     |
| <h5><del>`locationButtonVisible`</del></h5> | Boolean  |   false   |                                   | Use `componentsEnabled.geolocationButton` parameter instead.                                                                                                                                                                                                                                                                                                                     |                                                                             yes                                                                             |    3.0     |
| <h5>`panelWidths`</h5>                      |  Object  |   false   |  [Default](#panelWidths-default)  | <details><summary markdown="span">Dictionary for overriding of side-panel widths for each of the main components.</summary>See more details about panelWidths of custom panels [here](https://github.com/hslayers/hslayers-ng/wiki/Panel-header)</details>                                                                                                                       |                                                                                                                                                             |            | [Example](#panelWidths-example)       |
| <h5>`panelsEnabled`</h5>                    |  Object  |   false   | [Default](#panelsEnabled-default) | Dictionary for overriding panel visibility.                                                                                                                                                                                                                                                                                                                                      |
| <h5>`pureMap`</h5>                          | Boolean  |   false   |              `false`              | <details><summary markdown="span">Hide all GUI elements...</summary> leaving only the map itself. This is a shorthand for `componentsEnabled.guiOverlay: false` and `mapInteractionsEnabled: false`.</details>                                                                                                                                                                   |
| <h5><del>`sizeMode`</del></h5>              |  String  |   false   |           `fullscreen`            | Possible values: 'fullscreen', 'container'.                                                                                                                                                                                                                                                                                                                                      |                                                                             yes                                                                             |    yes     |
| <h5>`sidebarPosition`</h5>                  |  String  |   false   |              `right`              | One of 'left', 'right' or 'bottom'.                                                                                                                                                                                                                                                                                                                                              |
| <h5>`sidebarToggleable`</h5>                | Boolean  |   false   |              `true`               | <details><summary markdown="span">Enable sidebar function...</summary> to open/close sidebar (if false sidebar panel cannot be opened/closed through GUI)</details>                                                                                                                                                                                                              |
| <h5>`sidebarClosed`</h5>                    | Boolean  |   false   |     `window.innerWidth < 767`     | Specify whether sidebar should be opened or closed on startup. (_Version added: 1.12.0_)                                                                                                                                                                                                                                                                                         |
| <h5><del>`useIsolatedBootstrap`</del></h5>  | Boolean  |   false   |              `right`              | <details><summary markdown="span">Load bootstrap CSS from...</summary> node_modules/bootstrap/dist/css/bootstrap.isolated.css , which can be generated using `npm explore hslayers-ng -- npm run isolate-bootstrap` if hslayers-ng is dependency of your app or `npm run isolate-bootstrap` if you have cloned hslayers-ng repo directly. See [[Bootstrap isolation]].</details> |                                                                             yes                                                                             |    yes     |
| <h5><del>`theme`</del></h5>                 |  String  |   true    |                                   | Set the application style theme. (_Version added: 1.13.0_)                                                                                                                                                                                                                                                                                                                       | <details><summary markdown="span">yes, replaced by SASS variables...</summary> See [Styles](https://github.com/hslayers/hslayers-ng/wiki/Styles).</details> |            | [Example](#theme-example)             |
| <h5>`mobileBreakpoint`</h5>                 |  Number  |   false   |                767                | **Pixel** value of CSS breakpoint activating GUI changes for mobile view. Deactivated when 'sidebarPosition' is set to 'bottom'.                                                                                                                                                                                                                                                 |                                                                                                                                                             |            | `mobileBreakpoint: 767`               |

### _panelsEnabled default:_

```
{
    compositions: true,
    query: true, // info panel showing query layer results
    info: true, // REMOVED in 14.0, renamed to 'query'
    toolbar: false, // REMOVED in 14.0, moved to componentsEnabled
    draw: false,
    addData: true,
    layerManager: true,
    legend: true,
    print: true,
    saveMap: true,
    language: true,
    share: true,
    feature_crossfilter: true,
    featureTable: true,
    tracking: false,
    tripPlanner: false,
    mapSwipe: false, //A component for splitting a map into two parts with a slider, allowing the user to display the contents of different layers in
                     //parallel on top of each other.
    sensors: false,
}
```

### _panelWidths default_

```
{
      default: 425,
      ows: 700,
      composition_browser: 550,
      addData: 700,
    }
```

### _assetsPath example:_

For simple apps use `assetsPath: 'https://unpkg.com/hslayers-ng-app@3.1.0/assets/`' or alike (replace 3.1.0 with the actual version of HSL you are using)

In discontinued HSLayers-NG versions 1 and 2 this was set via:
` window.HSL_PATH + 'assets',`

### _componentsEnabled example:_

Since version 15.0 you can use `componentsEnabled` to control the order of tools in the toolbar -- it is the same as the order of "xToolbar" keywords (if set to `true`) in the `componentsEnabled` object.

```
{
    guiOverlay: true, //all GUI components at once
    sidebar: true, //REMOVED in 3.0. REPLACED BY sidebarPosition: 'invisible' //sidebar with UI panels. Visible panels can be set with panelsEnabled
                   //object,
    info: true, //composition status / loading info
    toolbar: true, //all toolbars at once: draw, search and measure
    drawToolbar: true, //toolbar to draw/edit features
    searchToolbar: true, //toolbar with search field
    measureToolbar: true, //toolbar to measure distances/areas
    geolocationButton: true, //button which allows to geolocate the user and optionally follow his/her position
    defaultViewButton: true, //button to zoom and pan to an initial extent
    mapControls: true, //buttons to zoom in/out and the scale
    basemapGallery: false, //Move basemaps list into separate GUI component located in the map
    mapSwipe: false, //Enables map-swipe right after app starts
    queryPopup: true, //Enables queryPopup functionality
}
```

### _panelWidths example:_

```
{
    compositions: 500
}
```

## Query

| Property                                   |                                                            Type                                                             | Mandatory |                                               Default Value                                               | Description                                                                                                                                     |                                                                                                                   Deprecated                                                                                                                    | Removed | Example                          |
| :----------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------: | :-------: | :-------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-----: | :------------------------------- |
| <h5>`additionalNonQueryablePanels`</h5>    |                                                Array&#60;string&#62;                                                 |   false   |                                                                                                           | Panel names to add to the default non-queryable list. When the main panel is one of these (or the defaults), map-click query is inactive. Default non-queryable panels: measure, compositions, analysis, sensors, tripPlanner. | | | |
| <h5>`customQueryPopupWidgets`</h5> |                                                  Array&#60;WidgetItem&#62;                                                  |   false   |                                                                                                           | Allows the user to add custom widgets to query popup.                                                                                           |
| <h5>`openQueryPanelOnDrawEnd`</h5> |                                                           Boolean                                                           |   false   |                                                                                                           | Specifies if query panel should be opened when finished drawing.                                                                                |
| <h5>`popUpDisplay`</h5>            |                                                 'none' , 'click' , 'hover'                                                  |   false   |                                                  `none`                                                   | When the feature pop-ups should be displayed. (_Version added: 1.23.0_)                                                                         |                                                                                                                                                                                                                                                 |         | [Example](#popUpDisplay-example) |
| <h5>`queryPoint`</h5>              |                                                         'notWithin'                                                         | 'hidden'  |                                                   false                                                   |                                                                                                                                                 | <details><summary markdown="span">How to display point clicked on the map...</summary> `'notWithin'` - Hides clicked point feature in case it would overlap with other features `'hidden'` - Hides clicked point feature at all times</details> |
| <h5>`query`</h5>                   |                                                           Object                                                            |   false   |                                                                                                           | Object for map-click query options (vector layer selection and styling).                                                                                                               | | | |
| <h5>`query.multi`</h5>             |                                                           Boolean                                                           |   false   |                                                  `false`                                                  | Allow selecting and displaying info about multiple vector layer features.                                                                       |
| <h5>`query.style`</h5>             | StyleLike (ol/style/Style or function)                                                                                       |   false   |                                                                                                           | OpenLayers style for selected vector features when querying. Used by the Select interaction.                                                                 | | | |
| <h5>`query.hitTolerance`</h5>      |                                                           Number                                                            |   false   |                                                    `0`                                                    | Pixel tolerance for hit-detection when clicking vector features. 0 means exact click; higher values make selection easier (e.g. on touch devices).                                                                 | | | |
| <h5>`queryPopupWidgets`</h5>       | <details><summary markdown="span">Show</summary>Array&#60;QueryPopupWidgetsType&#62; &#124; Array&#60;string&#62;</details> |   false   | <details><summary markdown="span">Show</summary>`['layer-name', 'feature-info', 'clear-layer']`</details> | <details><summary markdown="span">Configures query popup widgets...</summary>, the order in which they are generated, and visibility.</details> |

### _popUpDisplay example:_

- 'hover' - whenever mouse hovers the feature
- 'click' - when user clicks on the feature
- 'none' - no pop-ups ever.

### Custom popup widget

```
HsConfig.update({
      queryPopupWidgets: ['layer-name', 'wb-feature-info'],
      customQueryPopupWidgets: [
        {name: 'wb-feature-info', component: WbFeatureInfoComponent},
      ]
..
})

..

@Component({
  selector: 'wb-feature-info',
  templateUrl: './feature-info.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class WbFeatureInfoComponent
  extends HsQueryPopupWidgetBaseComponent
  implements OnInit
{
  layerDescriptor: any;
  attributesForHover: any[] = [];
  name = 'feature-info';
  @Input() data: {
    layerDescriptor: any;
    attributesForHover: any[];
    app: string;
    service: HsQueryPopupServiceModel;
  };
..
}
```

## External text feature actions

It is possible to zoom to features, display hover pop-up over them or do custom actions when user hovers, clicks or triggers any other event on external HTML elements such as links in text outside HSLayers-NG. To configure such behaviour set:

```
 domFeatureLink: [
      {
          domSelector: string;
          feature: string | Feature | Function(layer, domElement);
          event: string;
          actions: ['zoomToExtent' | 'panToCenter' | 'showPopup', 'hidePopup' | Function(feature, domElement, event)];
      }
  ]
```

- domSelector - a string containing CSS selector such as `#link1` or `.links`
- feature - Must be an ID property of feature, feature instance or a function, which will return one feature given a layer and an HTML element upon which the `event` was triggered on.
- event - any HTML event name on HTML element which can be handled by `addEventListener`
- actions - an array of predefined actions or a function to be executed on the found feature.

## Search

| Property                   |                 Type                 | Mandatory | Default Value  | Description                                                                                       | Deprecated | Removed | Example |
| :------------------------- | :----------------------------------: | :-------: | :------------: | :------------------------------------------------------------------------------------------------ | :--------: | :-----: | :------ |
| <h5>`geonamesUser`</h5>    |                String                |   true    |                | Geonames API username.                                                                            |
| <h5>`searchProvider`</h5>  | String &#124; Function &#124; Object |   false   | `['geonames']` | For adding additional geo-data search providers.                                                  |
| <h5>`search_provider`</h5> |                String                |   false   |                | Specify which search provider should be used. Can contain values: 'sdi4apps_openapi', 'geonames'. |

## Senslog

| Property           |  Type  | Mandatory | Default Value | Description                              | Deprecated | Removed | Example                     |
| :----------------- | :----: | :-------: | :-----------: | :--------------------------------------- | :--------: | :-----: | :-------------------------- |
| <h5>`senslog`</h5> | Object |   false   |               | Object containing senslog configuration. |            |         | [Example](#senslog-example) |

### _senslog example:_

```
{
    url: 'http://foodie.lesprojekt.cz:8080',
    user_id: 6, //Needed for senslogOT
    group: 'test', //Needed for MapLogOT
    user: 'test' //Needed for MapLogOT
}
```

## Sharing

| Property                              |   Type   | Mandatory | Default Value | Description                                                                              | Deprecated | Removed | Example                        |
| :------------------------------------ | :------: | :-------: | :-----------: | :--------------------------------------------------------------------------------------- | :--------: | :-----: | :----------------------------- |
| <h5>`permalinkLocation`</h5>          |  Object  |   false   |               | Specifies parameters for generation of shareable link of the map.                        |
| <h5>`permalinkLocation.origin`</h5>   |  String  |   false   |               | Domain name of URL where parmalink points to.                                            |
| <h5>`permalinkLocation.pathname`</h5> |  String  |   false   |               | Path name of application on the server which permalink points to.                        |
| <h5>`shortenUrl`</h5>                 | Function |   false   |               | By default tinyurl is used, but user provided function in config.shortenUrl can be used. |            |         | [Example](#shortenUrl-example) |
| <h5>`social_hashtag`</h5>             |  String  |   false   |               | Hashtag or any other text to append to title generated for sharing in social networks.   |

### _shortenUrl example:_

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

## Other

| Property                                     |         Type          | Mandatory |      Default Value      | Description                                                                                                                                                                                                                                                                                                                                                                       | Deprecated | Removed | Example                                    |
| :------------------------------------------- | :-------------------: | :-------: | :---------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------: | :-----: | :----------------------------------------- |
| <h5>`configValidationRules`</h5>             | Array&#60;Object&#62; |   false   |                         | Custom rules to validate the app config. See also `useDefaultValidationRules`. (_Version added: 16.0.0_)                                                                                                                                                                                                                                                                          |            |
| <h5><del>`crossfilterable_layers`</del></h5> | Array&#60;Object&#62; |   false   |                         | <details><summary markdown="span">Layers to be crossfilterable...</summary> Each element is an object which contains layer indexes and feature property to group/count the features.</details>                                                                                                                                                                                    |    yes     |   yes   | [Example](#crossfilterable_layers-example) |
| <h5>`defaultDrawLayerPath`</h5>              |        String         |   false   |    `User generated`     | Default layer path (container) for newly added drawing layers. (_Version added: 1.14.0_)                                                                                                                                                                                                                                                                                          |
| <h5>`enabledLanguages`</h5>                  |        String         |   false   |        `cs, lv`         | <details><summary markdown="span">Used for setting available languages for the application...</summary>, that can later be switched to inside the "Change language" panel. (_Version added: 3.1.0_)</details>                                                                                                                                                                     |            |         | [Example](#enabledLanguages-example)       |
| <h5>`language`</h5>                          |        String         |   false   |          `en`           | Used for setting application language on load. (_Version added: 2.5.0_)                                                                                                                                                                                                                                                                                                           |            |         | [Example](#_additionalLanguages-example)   |
| <h5>`additionalLanguages`</h5>               | [key: string]: string |   false   |                         | Allows adding natively not supported languages. (_Version added: 2.5.0_)                                                                                                                                                                                                                                                                                                          |            |         | [Example](#language-example)               |
| <h5>`preserveLastSketchPoint`</h5>           |        Boolean        |   false   |         `false`         | <details><summary markdown="span">Determines whether the last point of drawn (sketch) feature...</summary> should be preserved or not. If yes, minimum of 3 saved vertices are necessary to finish drawing of polygon (2 otherwise). (_Version added: 2.4.0_)</details>                                                                                                           |
| <h5>`proxyPrefix`</h5>                       |        String         |   false   | `/cgi-bin/hsproxy.cgi?` | <details><summary markdown="span">Url to use for proxy in which case url=...</summary> parameter is added to the get request. If other proxy service is used non-encoded url will be added directly to the proxyPrefix specified e.g. "/proxy/https://www.google.com" in case of "/proxy/".</details>                                                                             |
| <h5>`useProxy`</h5>                          |        Boolean        |   false   |         `true`          | Whether to use proxy or not. Might be useful in Cordova apps, where proxying is not needed.                                                                                                                                                                                                                                                                                       |
| <h5>`translationOverrides`</h5>              |        Object         |   false   |                         | (_Version added: 2.5.0_)                                                                                                                                                                                                                                                                                                                                                          |            |         | [Example](#translationOverrides-example)   |
| <h5>`errorToastDuration`</h5>                |        Number         |   false   |     <h5>`1000`</h5>     | Duration of toast error message visibility [ms]                                                                                                                                                                                                                                                                                                                                   |            |         |                                            |
| <h5>`toastAnchor`</h5>                       |        String         |   false   |           map           | Controls where toast notifications are anchored to                                                                                                                                                                                                                                                                                                                                |            |         |                                            |
| <h5>`toastPosition`</h5>                     |        String         |   false   |      bottom-center      | Controls the position of toast notifications                                                                                                                                                                                                                                                                                                                                      |            |         |                                            |
| <h5>`useDefaultValidationRules`</h5>         |        Boolean        |   false   |          true           | Whether the app shall perform the default validations of app config. See also `configValidationRules`. (_Version added: 16.0.0_)                                                                                                                                                                                                                                                  |            |         |                                            |
| <h5>`laymanUrlExceptions`</h5>               |        Object         |   false   |                         | <details><summary markdown="span">Configuration to mark URLs that should NOT be treated as Layman...</summary> even if the generic detection says they are. If any condition matches, the URL is treated as non-Layman. Supports three types of patterns: `startsWith` (array of strings), `includes` (array of strings), and `regex` (array of regex pattern strings).</details> |            |         | [Example](#laymanUrlExceptions-example)    |

### _configValidationRules example:_

```
configValidationRules: [
  {
    condition(config) {
      return !config.social_hashtag;
    },
    message: 'Social hashtag must be provided!',
  },
],
```

### _translationOverrides example:_

```
translationOverrides: {
    "lv": {
      "open": "atvērt",
      "SENSORS": {
        "Humidity": "Mitrums",
        "Radiation": "Radiāciju",

```

### _crossfilterable_layers example:_

```
[{
    layer_ix: 1,
    attributes: ["http://gis.zcu.cz/poi#category_osm"]
}]
```

### _enabledLanguages example:_

```
enabledLanguages: "lv, cs",
```

### _additionalLanguages example:_

```
 //Use together with `enabledLanguages` and `translationOverrides`.
  "language": "esp",
  "enabledLanguages": "esp,en,lv",
  "additionalLanguages": {
   "esp": "Espanol"
   }
```

### _language example:_

```
language: "en",
```

### _laymanUrlExceptions example:_

```
laymanUrlExceptions: {
    startsWith: ['https://external-service.com'],
    includes: ['/geoserver/', '/mapserver/'],
    regex: ['/wms\\?.*version=1\\.1\\.0/']
}
```
