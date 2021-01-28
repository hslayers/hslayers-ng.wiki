## Layer
We extend the OpenLayers' [Layer](https://openlayers.org/en/latest/apidoc/module-ol_layer_Layer-Layer.html) definition object with the following parametres:

* `abstract: String` - abstract information about the layer
* `active: Boolean`
* `Attribution: Object` - object of type
  * `LogoURL: Object` - containing image format and URL path to the image
    * `Format: String` - image format
    * `OnlineResource: String` - image URL path
  * `OnlineResource: String` - URL to resource domain
  * `Title: String` - attribution title
* `base: Boolean` - layer will act as base layer for the map
* `BoundingBox: Array<Object>`
* `cluster: Boolean` - layer containing features will be grouped into clusters based on the viewing distance
* `Copyright`
* `customInfoTemplate`
* `declutter: Boolean` - layer containing features that will overlap will be hidden based on the viewing distance
* `definition: Object` - object of type
  * `format: String`
  * `url: String`
* `dimensions: Object` - object of type
* `dimensions_time: Object | Array<Object>`
* `editor: Object` - object of type
  * `editable: Boolean`
* `enableProxy: Boolean`
* _`events-suspended: Number`_ (readonly)
* `exclusive: Boolean`
* `featureInfoLang`
* `from_composition: Boolean` - layer loaded from composition 
* `getFeatureInfoTarget: String` - name of the component responsible for displaying layer information
* `hsFilters`
* _`hsOriginalStyle`_ (readonly) - object type of Openlayers Style object
* _`hs-layman-synchronizing: Boolean`_ (readonly)
* `img`
* `info_format`
* `inlineLegend: Boolean` - layer legend will be visible inside layer editor tab
* `Layer`- object type of another layer (sub-layer) 
* `laymanLayerDescriptor: HsLaymanLayerDescriptor`
* `legendImage: SafeResourceUrl` - URL to static legend image
* `legends: Array<String>` - array of legend URLs
* _`manuallyAdded: Boolean`_ (readonly)
* `MaxScaleDenominator`
* `metadata: String` - URL to layers metadata
* `Metadata: String` - URL to layers metadata
* `MetadataURL: String` - URL to layers metadata
* `minimumTerrainLevel: Number`
* `minScale: Number`
* `maxScale: Number`
* `name: String`
* `onFeatureSelected: Function` - custom action for clicked feature on the map
* `path: String`
* `popUp: Object` - object of type
  * `attributes: Array<String> | Array<Object>` - containing either names of attributes to display or objects of type
    * `attribute: String` - name of the attribute
    * `displayFunction?: Function` - alternative function to format the attribute value
    * `label?: String` - alternative label to display instead of the attribute name
* `popupClass`
* `position`
* `queryable: Boolean`
* `queryCapabilities`
* `queryFilter`
* `removable: Boolean`
* `saveState`
* `show_in_manager: Boolean` - layer is visible inside Layermanager panel
* `sublayers: Array<Object>` - array of layer sub-layers
* `thumbnail: Object` - object of type
* `title: String` - layer title
* `virtualAttributes: Object`

## Feature
Additionally, we extend OpenLayers' [Feature](https://openlayers.org/en/latest/apidoc/module-ol_Feature-Feature.html) with these parametres:
* `features: Array<Feature>` - array of features when the source is clustered, undefined otherwise
* `highlighted: Boolean` - feature is currently selected
* `hstemplate`
* `is_hs_composition_extent: Boolean`
* `label: String`
* `name: String`
* `record`
* `title: String`
* `unit_id: String | Number` - sensor unit identity
* `wp: Waypoint`

## Source
Additionally, we extend OpenLayers' [Source](https://openlayers.org/en/latest/apidoc/module-ol_source_Source-Source.html) with these parametres:
* `loaded: Boolean`