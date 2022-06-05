The interpolated layer is a combination of [Openlayers](https://openlayers.org/) (abbr. OL) [Image layer](https://openlayers.org/en/latest/apidoc/module-ol_layer_Image-ImageLayer.html) and OL [Vector layer](https://openlayers.org/en/latest/apidoc/module-ol_layer_Vector-VectorLayer.html) that uses the [HSLayers](https://ng.hslayers.org/) InterpolatedSource class as its source. InterpolatedSource extends the [IDW](https://viglino.github.io/ol-ext/doc/doc-pages/ol.source.IDW.html) (Inverse distance weighting interpolated source - [Shepard's method](https://en.wikipedia.org/wiki/Inverse_distance_weighting)) class of the [ol-ext](https://viglino.github.io/ol-ext/doc/doc-pages/index.html) library, which inherits the OL [ImageCanvas](https://openlayers.org/en/latest/apidoc/module-ol_source_ImageCanvas-ImageCanvasSource.html) class. InterpolatedSource uses the OL [Vector source](https://openlayers.org/en/latest/apidoc/module-ol_source_Vector-VectorSource.html) class to provide the user the ability to define feature loading strategy and source loader functionality, to obtain the features. There is also an option to provide static features without using feature loader. To generate a [raster image](https://www.computerhope.com/jargon/r/raster.htm), displaying data interpolation, the user must provide value (weight), by which the image can be generated. As a result, collected features are parsed, weight values are [normalized](https://en.wikipedia.org/wiki/Normalization_(statistics)) (between 0 and 100) and the image is drawn and displayed over the map. The user also has the option to change the color ramp. It can be either a string value – name representing one of the available [color maps](https://github.com/bpostlethwaite/colormap/blob/master/colormaps.png) – or a function, which handles color selection for each feature's weight value.

[[/img/idw-layer.png|Interpolated layer]]

# InterpolatedSource options

| Property | Type | Mandatory | Default Value | Description            | Example |
| :-----   | :-:  | :--------:| :-----------: | :--------------------- | :------ |
|<h5>`maxFeaturesInCache`</h5>|Number|false|The largest number that can be represented in JavaScript|Maximum number of features to cache|300|
|<h5>`maxFeaturesInExtent`</h5>|Number|false|The largest number that can be represented in JavaScript|Maximum number of features to load per extent change|100|
|<h5>`features`</h5>|Array&#60;Feature&#60;Geometry&#62;&#62;|false|undefined|Static features|see [example](https://github.com/hslayers/hslayers-ng/wiki/Interpolated-layer#static-features) below|
|<h5>`weight`</h5>|String|true|undefined|Feature's property that holds a number value, and will be used to calculate interpolation|'myWeight'|
|<h5>`loader`</h5>|A callback function returning Array&#60;Feature&#60;Geometry&#62;&#62;|false|undefined|Function used to load features from external source|see [example](https://github.com/hslayers/hslayers-ng/wiki/Interpolated-layer#how-to-create-an-interpolatedsource) below|
|<h5>`strategy`</h5>|[LoadingStrategy](https://openlayers.org/en/latest/apidoc/module-ol_loadingstrategy.html)|false|undefined|A function that determines which extents are loaded and which are not|see [example](https://github.com/hslayers/hslayers-ng/blob/develop/projects/hslayers/src/common/layers/hs.source.interpolated.ts#L37) in the code|
|<h5>`colorMap`</h5>|A string containing one of colormap [names](https://github.com/bpostlethwaite/colormap/blob/master/colormaps.png) or a callback function that takes number as parameter and returns Array&#60;Number&#62;|false|undefined|A function that takes normalized weight value, creates number array, representing a color, and returns it|'jet','jet-reverse'|

### How to create an InterpolatedSource

```
const interpolatedSource = new InterpolatedSource({
        maxFeaturesInCache: 500,
        maxFeaturesInExtent: 100,
        features: [],
        weight: () => {
          return 'fac2020';
        },
        loader: async ({extent, projection}) => {
          interpolatedSource.cancelUrlRequest.next();
          const extentIn4326 = transformExtent(extent, projection, 'EPSG:4326');
          const url = this.hsUtilsService.proxify(
            interpolatedSource.createIDWSourceUrl(
              'Place Your feature service URL here',
              extentIn4326
            ),
            app.name
          );
          try {
            const response: any = await lastValueFrom(
              this.httpClient.get(url).pipe(
                takeUntil(interpolatedSource.cancelUrlRequest),
                catchError(async (e) => {})
              )
            );
            return interpolatedSource.parseFeatures(response, projection);
          } catch (error) {}
        },
        colorMap: 'jet',
      });
```

### How to add Interpolated layer to the map

```
      const idwLayer = new ImageLayer({
        properties: {title: 'IDW layer'},
        source: interpolatedSource as any,
        opacity: 0.5,
      });
```

Vector layer is mandatory, otherwise nothing will be loaded with source loader
```
      const idwVectorLayer = new VectorLayer({
        properties: {
          showInLayerManager: false,
          visible: idwLayer.getVisible(),
        },
        style: new Style(),
        source: interpolatedSource.getSource(),
      });
```
Set vector layer's visibility based on image layer, needed so that the loader is disabled once the image layer is not visible on the map.

```
      idwLayer.on('change:visible', (e) => {
        idwVectorLayer.setVisible(e.target.getVisible());
      });
```
Add both layers as HsConfig [default_layers](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#default_layers).

### Color map function

```
colorMap: (v: number) => {
//Make Your logic here and generate color
 let color = [0, 0, 0, 255];
          if (isNaN(v)) {
            return color;
          }
          switch (true) {
            case v < 20:
              color = [0, 0, 255, 255];
              break;
            case v < 40:
              color = [0, 125, 125, 255];
              break;
            case v < 60:
              color = [0, 255, 0, 255];
              break;
            case v < 80:
              color = [125, 125, 0, 255];
              break;
            case v <= 100:
            case v > 100:
              color = [255, 0, 0, 255];
              break;
            default:
              color = [0, 0, 0, 255];
          }
          return color;
}
```

### Static features

```
getStaticFeatures(): Feature[] {
for (let i = 0; i < 100; ++i) {
        const coordinates = [
          2 * e * Math.random() - e,
          2 * e * Math.random() - e,
        ];
        features[i] = new Feature({
          geometry: new Point(coordinates),
          name: 'test',
          population: Math.round(Math.random() * 5000000),
          val: this.getRandomInt(0, 100),
        });
      }
 return features;
}
```
