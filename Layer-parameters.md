## Layer
We extend the OpenLayers' [Layer](https://openlayers.org/en/latest/apidoc/module-ol_layer_Layer-Layer.html) definition object with the following parametres:

* `abstract: String` - Abstract information about the layer
* `active: Boolean`
* `Attribution` - object of type
  * `LogoURL: Object` - containing image format and URL path to the image
    * `Format: String` - image format
    * `OnlineResource: String` - image URL path
  * `OnlineResource: String` - URL to resource domain
  * `Title: String` - Attribution title
* `base: Boolean` - Sets layer as base layer for the map
* `BoundingBox: Array<Object>`
* `cluster: Boolean` - If set to 'true', layer containing features will be grouped into clusters based on the viewing distance
* `Copyright`
* `customInfoTemplate`
* `declutter: Boolean` - If set to 'true', layer containing features that will overlap will be hidden based on the viewing distance
* `definition` - object of type
  * `format: String`
  * `url: String`
* `dimensions` - object of type
* `dimensions_time: Object | Array<Object>`
* `editor` - object of type
  * `editable: Boolean`
* `enableProxy: Boolean`
* _`events-suspended: Number`_ (readonly)
* `exclusive: Boolean`
* `featureInfoLang`
* `from_composition: Boolean` - Layer loaded from composition 
* `getFeatureInfoTarget: String` - Name of the component responsible for displaying layer information
* `hsFilters`
* _`hsOriginalStyle`_ (readonly) - object type of Openlayers Style object
* _`hs-layman-synchronizing: Boolean`_ (readonly)
* `img`
* `info_format`
* `inlineLegend: Boolean` - If set to 'true', layer legend will be visible inside layer editor tab
* `Layer`- object type of another layer (sub-layer) 
* `laymanLayerDescriptor: HsLaymanLayerDescriptor`
* `legendImage`
* `legends`
* _`manuallyAdded`_ (readonly)
* `MaxScaleDenominator`
* `metadata`
* `Metadata`
* `MetadataURL`
* `minimumTerrainLevel`
* `minScale`
* `maxScale`
* `name: String`
* `onFeatureSelected: Function`
* `path: String`
* `popUp` - object of type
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
* `show_in_manager: Boolean`
* `sublayers`
* `subLayers`
* `thumbnail`
* `title: String`
* `virtualAttributes: Array`

## Feature
Additionally, we extend OpenLayers' [Feature](https://openlayers.org/en/latest/apidoc/module-ol_Feature-Feature.html) with these parametres:
* `features: Array<Feature>` - Array of features when the source is clustered, undefined otherwise
* `highlighted: Boolean`
* `hstemplate`
* `is_hs_composition_extent: Boolean`
* `label: String`
* `name: String`
* `record`
* `title: String`
* `unit_id`
* `wp: Waypoint`

## Source
Additionally, we extend OpenLayers' [Source](https://openlayers.org/en/latest/apidoc/module-ol_source_Source-Source.html) with these parametres:
* `loaded: Boolean`