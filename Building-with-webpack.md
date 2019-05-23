If you are creating your own app.js and not using the provided bundled one, the source will need to be compiled using webpack.
Example webpack configuration files are provided at https://github.com/hslayers/examples/tree/webpack/full

```
import 'bootstrap/dist/css/bootstrap.min.css';
import 'openlayers/css/ol.css';
import 'hslayers-ng/css/app.css';
import 'hslayers-ng/css/whhg-font/css/whhg.css';

import ol from 'ol';
import toolbar from 'toolbar';
import print from 'print';
import query from 'query';
import search from 'search';
import measure from 'measure';
import permalink from 'permalink';
import info from 'info';
import ds from 'datasource_selector';
import sidebar from 'sidebar';
import ows from 'ows';
import bootstrapBundle from 'bootstrap/dist/js/bootstrap.bundle';

var module = angular.module('hs', [
    'hs.layermanager',
    'hs.query',
    'hs.print',
    ...
    //**  List of Hslayers components
]);

/* Here goes code to modify the UI for extra functionality */
module.directive(
    'hs', [
        'config', 'Core',
        function(config, Core) {
            return {
                /* A different layout of the application can be achieved by changing the main template*/
                template: require('hslayers.html'),
                link: function(scope, element) {
                    Core.fullScreenMap(element);
                }
            };
        }
    ]);

/* Here goes configuration of layers, viewport and HsLayers components */
module.value('config', {
    /* Here goes layer definitions which can be ordinary OL layers with extra parameters which are interpreted by HsLayers or some special layer types which are unique to HsLayers */
    default_layers: [
        new ol.layer.Tile({
            source: new ol.source.OSM(),
            title: "Base layer",
            base: true,
            path: 'Roads/Additional Cycling routes'
        })
    ],
    default_view: new ol.View({
        center: ol.proj.transform([6.1319, 49.6116], 'EPSG:4326', 'EPSG:3857'), //Latitude longitude    to Spherical Mercator
        zoom: 13,
        units: "m"
    })
});

/* The main code which does extra things apart from HsLayers components is located in the controller function below*/
module.controller('Main', ['$scope', 'Core', '$compile', 'hs.map.service', 'hs.compositions.service_parser', '$timeout',
    /* The order of function parameters must match the array of component names above */
    function($scope, Core, $compile, hsmap, composition_parser, $timeout) {
        $scope.hsl_path = config.hsl_path; //Get this from hslayers.js file
        /* Core component is responsible for bootstrapping the application and managing top level interface such as panels and toolbar */
        $scope.Core = Core;

        /* We can listen to event emited by components such as layer manager and hide a layer which was added by code or by user for example*/
        $scope.$on('layermanager.updated', function(data, layer) {
            if (layer.get('base') != true && layer.get('always_visible') != true) {
                layer.setVisible(true);
            }
        });

        /* To hide certain panels even if they are loaded as a dependency to other component use panelEnabled function */
        Core.panelEnabled('compositions', false);
        Core.panelEnabled('permalink', false);

    }
]);

```

To build execute in terminal:

`webpack --config webpack.dev.conf --progress`