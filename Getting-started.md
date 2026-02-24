# HSLayers-NG mapping library

HSLayers-NG is a library which extends OpenLayers 6 functionality by providing a foundation to build map GUI and extra components such as layer manager, permalink generating, styling of vector features, including OpenGIS® Web Map Service Interface Standard (WMS) layers to the map in a user friendly way etc.  

Check out the examples to get an idea:  
* http://ng.hslayers.org/examples/
* http://opentransportnet.eu/create-maps
* http://sdi4apps.eu/spoi/

## Before You Start

HSLayers-NG is built on top of two major things: [OpenLayers](https://openlayers.org) library and [Angular](https://angular.io) framework. So in order to work with HSLayers-NG you should have some understanding of both.
OpenLayers has a nice [tutorial workshop](https://openlayers.org/workshop/) to start with.

*This page describes how to create a HSLayers-NG based application with hslayers-ng 3.0 and newer. For a guide for older, no-longer actively maintained, versions see [[Getting started (for HSLayers NG 1.x)]] and [[Getting started (for HSLayers NG 2.x)]]. If you are looking for an upgrade guide then check [[Upgrading from version 1.x]] and [[Upgrading from version 2.x]].*

## Create your first HSLayers-NG application

If you have not already done it before, install [Node](https://nodejs.org/en/) along with [npm](https://www.npmjs.com/).

### Pre-build application

Create new directory for your app, e.g. 'first-app' and navigate to it. If you intend to use a package manager, you can install from NPM:

```
npm install hslayers-ng-app
```

Create empty HTML document and include `<hslayers-app></hslayers-app>` Where you want the map to appear.

Include hslayers-ng styles in the document's `<head>`:
```html
<link rel="stylesheet" href="node_modules/hslayers-ng-app/styles.css">
```

Alternatively, if you do not want to use a package manager, you can use CDN service like UNPKG or jsDelivr to get the code. In that case, just include styles like:
```html
<link rel="stylesheet" href="https://unpkg.com/hslayers-ng-app@16.4.0/styles.css">
```

NPM version is meant to be integrated into CMS (We use [Wagtail](https://wagtail.org/), btw), so it does not include Bootstrap styles and the icons pack. To run the app on its own, add the necessary imports:
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" crossorigin="anonymous">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css" crossorigin="anonymous">
```

Include hslayers-ng-app bundle scripts: _(NOTE: the order of loading is mandatory)_
```html
<script src="node_modules/hslayers-ng-app/runtime.js"></script>
<script src="node_modules/hslayers-ng-app/polyfills-es5.js"></script>
<script src="node_modules/hslayers-ng-app/polyfills.js"></script>
<script src="node_modules/hslayers-ng-app/vendor.js"></script><!-- Must be included since 4.x -->
<script src="node_modules/hslayers-ng-app/main.js"></script>
```

Analogically, you can load the scripts from a CDN instead:
```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" crossorigin="anonymous"></script>
<script src="https://unpkg.com/hslayers-ng-app@16.4.0/runtime.js"></script>
<script src="https://unpkg.com/hslayers-ng-app@16.4.0/polyfills-es5.js"></script>
<script src="https://unpkg.com/hslayers-ng-app@16.4.0/polyfills.js"></script>
<script src="https://unpkg.com/hslayers-ng-app@16.4.0/vendor.js"></script><!-- Must be included since 4.x -->
<script src="https://unpkg.com/hslayers-ng-app@16.4.0/main.js"></script>
```

### Configuration

A global hslayersNgConfig function needs to be created. It returns a JSON object which describes the application's looks, behaviour and data to display. See [Configuration options](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters) for the list of available config options. HSLayers-NG exposes OpenLayers as global 'ol' variable, which is used in defining layers and configuration.

<a href="https://codepen.io/raitisbe/pen/yLgzmgr"> <img align="right" src="https://raw.githubusercontent.com/wiki/hslayers/hslayers-ng/assets/codepen.svg?raw=true" width="24" height="24"></a>
```html
<script>
    function hslayersNgConfig(ol) {
      return {
        assetsPath: 'node_modules/hslayers-ng-app/assets/',
        default_layers: [
          new ol.layer.Tile({
            source: new ol.source.OSM(),
            title: "OpenStreetMap",
            base: true,
            visible: true,
            removable: false
          })
        ],

        default_view: new ol.View({
          center: ol.proj.fromLonLat([17.474129, 52.574000]),
          zoom: 4,
          units: "m"
        })
      }
    } 
  </script>
  ```
Now you can deploy your application through any web server. If you want to try locally you can use simple web server provided by the npm package [http-server](https://www.npmjs.com/package/http-server) by running

`npm i http-server`
`npx http-server -a localhost -p 8000`

Now browse to the app at `http://localhost:8000/`. You can see a live example of this application [here](http://ng.hslayers.org/examples/simple-app/).


### Using HSLayers-NG components in existing Angular application

If you have not already done it before, install [Node](https://nodejs.org/en/) along with [npm](https://www.npmjs.com/).

Some example HTML files are provided in https://github.com/hslayers/examples repository.

First you need to install hslayers library instead of hslayers-ng-app:
```
npm i hslayers-ng
```

Add peer dependencies:
`npm i bootstrap@^5.3 ol@^10.5.0 @angular/cdk@^20 @angular/common@^20 @angular/core@^20 @angular/forms@^20 @angular/compiler@^20 @angular/platform-browser@^20 @angular/platform-browser-dynamic@^20 @angular/localize@^20 @ngx-translate/core@^17 @ngx-translate/http-loader@^17 deepmerge@^4.0.0 dayjs@^1.0.0 @ng-bootstrap/ng-bootstrap@^19 ol-popup@^5.0.0 proj4@^2.19.0 share-api-polyfill@^1.0.0 rxjs@^7.8.0 zone.js@~0.15.0 xml-js@^1.6.11 ngx-cookie-service@^20 geostyler-style@^10.0.0 geostyler-sld-parser@^7 geostyler-openlayers-parser@^5 geostyler-legend@5 geostyler-qgis-parser@^4 ngx-color@^10 queue@^7 resumablejs@^1 jszip@^3 polygon-splitter@^0.0.11 polygon-clipping@^0.15.3 @popperjs/core@^2 ol-ext@^4 big.js@^7 hammerjs@2`

Once installed you need to import our main HslayersModule in your AppModule
```js
import {HslayersModule} from 'hslayers-ng/core';
@NgModule({
  imports: [BrowserModule, HslayersModule],
  declarations: [AppComponent],
})
export class YourAppModule {}
```

Add hslayers to your component's html (app.component.html) with some optional styling used to position it in the page.
```html
<style>
    hslayers {
      position: relative; 
      height: 100vh
    }
    @media only screen and (max-width: 600px) {
    hslayers {
      height: calc(100vh - 96px)
    }
  }
</style>
<hslayers></hslayers>
```

Import HsConfig service to set configuration options for hslayers map. It can be done also later using the update function.

```js
export class AppComponent {
  constructor(private HsConfig: HsConfig) {
    this.HsConfig.update({
      assetsPath: 'assets/hslayers-ng',
      proxyPrefix: '/proxy/',
      default_layers: [
        new VectorLayer({
          title: 'Bookmarks',
          popUp: {
            attributes: ['name'],
          },
        })
      ]
    })
  }
```

The configuration options can also be set using attribute on `<hslayers>` element:
```html
<hslayers [config]="config"></hslayers>
```
```js
export class AppComponent {
  config = {
      assetsPath: 'assets/hslayers-ng',
      proxyPrefix: '/proxy/'
  }
```
Initiation of components.

Unlike hslayers-app, hslayers library (since v14) demands its users to manually initiate some of its functionality (panels, overlays) in order to improve final bundle size of container application.
There are few options of how to handle this task. 

First would be the one used internally in hslayers-app - `createActivePanels` and `createGuiOverlay` methods provided by their constructorServices.
This will result in creation of multiple chunks (chunk per component basically) which will be requested by browser only when necessary e.g. `hsConfig.panelsEnabled` or `hsConfig.componentsEnabled` value for the respective component is set to `true`. 

```js
/**
* Dynamic panels
*/
import {HsPanelConstructorService} from 'hslayers-ng/shared/panel-constructor';
/**
* Dynamic overlays
*/
import {HsOverlayConstructorService} from 'hslayers-ng/shared/panel-constructor';

...


/**
* CREATE COMPONENTS BASED ON PANELS ENABLED CONFIG 
*/
this.hsPanelConstructorService.createActivePanels();

/**
 * SAME FOR GUI OVERLAY - based on componentsEnabled
 *  - toolbars
 *  - popup
 *  - mapGallery, geolocation etc.
 */
HsOverlayConstructorService.createGuiOverlay();
```
Other option is to enable each component individually - omitting services with dynamic imports (constructors)
so that no lazy chunks are part of the build, only treeshaken parts included in main/vendor bundle

* Create layermanager-gallery map overlay using create method provided by HsOverlayContainerServices
```js
this.hsOverlayContainerServices.create(HsLayerManagerGalleryComponent, {});
```
* Create layermanager component and its sidebar button
```js
this.HsPanelContainerService.create(HsLayerManagerComponent, {});
this.hsSidebarService.addButton(
 this.hsSidebarService.buttonDefinition['layerManager'],
);
```

***
   
## Proxy
For providing proxy functionality (to overcome CORS) you can use hslayers-server application.

It is a Node.js application based on [cors-anywhere](https://github.com/Rob--W/cors-anywhere) that you can install by:
```
npm i hslayers-server
```

Run with:
`npm start`

To use this proxy in HSLayers-NG application, you have to set the proxyPrefix parameter in the config 
which specifies the proxy url, e.g.

```js
proxyPrefix: '/proxy/'
```

## Contact

h4e@lesprojekt.cz
