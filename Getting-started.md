# HSLayers-NG mapping library

HSLayers-NG is a library which extends OpenLayers 6 functionality by providing a foundation to build map GUI and extra components such as layer manager, permalink generating, styling of vector features, including OpenGIS® Web Map Service Interface Standard (WMS) layers to the map in a user friendly way etc.  

Check out the examples to get an idea:  
* http://ng.hslayers.org/examples/
* http://opentransportnet.eu/create-maps
* http://sdi4apps.eu/spoi/

## Before You Start
**This page describes how to create a HSLayers-NG based application with hslayers-ng 3.0 and newer. For a guide for older, no-longer actively maintained, versions see [[Getting started (for HSLayers NG 1.x)]] and [[Getting started (for HSLayers NG 2.x)]]. If you are looking for an upgrade guide then check [[Upgrading from version 1.x]] and [[Upgrading from version 2.x]].**

HSLayers-NG is built on top of two major things: [OpenLayers](https://openlayers.org) library and [Angular](https://angular.io) framework. So in order to work with HSLayers-NG you should have some understanding of both.
OpenLayers has a nice [tutorial workshop](https://openlayers.org/workshop/) to start with.

## Create your first HSLayers-NG application

If you have not already done it before, install [Node](https://nodejs.org/en/) along with [npm](https://www.npmjs.com/).

### Installation

Create new directory for your app, eg. 'first-app', navigate to it and run the following in terminal:

```
npm install hslayers-ng-app
```

Create empty html page and include `<hslayers-app></hslayers-app>` Where you want the map to appear.

Include hslayers-ng styles in page `<head>`:
```
<link rel="stylesheet" href="node_modules/hslayers-ng-app/styles.css">
```

Include hslayers-ng-app bundle scripts: _(NOTE: the order of loading is mandatory)_
For version 3.x:
```
<script src="node_modules/hslayers-ng-app/runtime.js" defer></script>
<script src="node_modules/hslayers-ng-app/polyfills-es5.js" nomodule defer></script>
<script src="node_modules/hslayers-ng-app/polyfills.js" defer></script>
<script src="node_modules/hslayers-ng-app/main.js" defer></script>
```
For version 4.x:
```
<script src="node_modules/hslayers-ng-app/runtime.js"></script>
<script src="node_modules/hslayers-ng-app/polyfills-es5.js"></script>
<script src="node_modules/hslayers-ng-app/polyfills.js"></script>
<script src="node_modules/hslayers-ng-app/vendor.js"></script><!-- Must be included since 4.x -->
<script src="node_modules/hslayers-ng-app/main.js"></script>
```
### Configuration

A global hslayersNgConfig function needs to be created. It returns a JSON object which describes the application's looks, behavior and data to display. See [Configuration options](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters) for the list of available config options. HSLayers-ng exposes OpenLayers as global 'ol' variable, which is used in defining layers and configuration.

<a href="https://codepen.io/raitisbe/pen/yLgzmgr"> <img align="right" src="https://raw.githubusercontent.com/wiki/hslayers/hslayers-ng/assets/codepen.svg?raw=true" width="24" height="24"></a>
```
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


### Using Hslayers-NG components in existing Angular application
Some example html files are provided in https://github.com/hslayers/examples repository.

First you need to install hslayers library instead of hslayers-ng-app:
```
npm i hslayers-ng
```

Add peer dependencies:
`npm i bootstrap@^5.0.0 ol@^6.0.0 @angular/cdk@^12 @angular/common@^12 @angular/core@^12 @angular/forms@^12.0.0 @ngx-translate/core@^13 @ngx-translate/http-loader@^6.0.0 deepmerge@^4.0.0 dayjs@^1.0.0 @ng-bootstrap/ng-bootstrap@^10.0.0 ol-popup@^4.0.0 proj4@^2.6.0 share-api-polyfill@^1.0.0 @angular/compiler@^12.0.0 @angular/platform-browser@^12.0.0 @angular/platform-browser-dynamic@^12.0.0 @angular/localize@^12.0.0 rxjs@^6.0.0 zone.js@^0.11.3 xml-js@^1.0.0 ngx-cookie-service@^12.0.0 geostyler-style@^5 geostyler-sld-parser@^3 geostyler-openlayers-parser@^3 geostyler-legend@^2 ngx-color@^7 queue resumablejs d3 geotiff@^1.0.8 jszip@3 polygon-splitter polygon-clipping geostyler-qgis-parser` 

Once installed you need to import our main HslayersModule in your AppModule
```
import {HslayersModule} from 'hslayers-ng';
@NgModule({
  imports: [BrowserModule, HslayersModule],
  declarations: [AppComponent],
})
export class YourAppModule {}
```

Add hslayers to your components html (app.component.html) with some optional styling used to position it in the page.
```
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

```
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
```
<hslayers [config]="config"></hslayers>
```
```
export class AppComponent {
  config = {
      assetsPath: 'assets/hslayers-ng',
      proxyPrefix: '/proxy/'
  }
```
    
## Proxy
For providing proxy functionality (to overcome CORS) you can use hslayers-server application.

It is a Node.js application based on [cors-anywhere](https://github.com/Rob--W/cors-anywhere) that you can install by:
```
npm i hslayers-server
```

Run with:
`npm start`

To use this proxy in HSLayers-NG application, you have to set the proxyPrefix parameter in the config 
which specifies the proxy url, eg.

```
proxyPrefix: '/proxy/'
```

## Contact

raitisbe@gmail.com
