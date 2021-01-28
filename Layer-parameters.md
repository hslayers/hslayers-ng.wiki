## Layer
We extend the OpenLayers' [Layer](https://openlayers.org/en/latest/apidoc/module-ol_layer_Layer-Layer.html) definition object with the following parametres:

* `abstract` - {string}
* `active: Boolean`
* `Attribution`
* `base`
* `BoundingBox`
* `cluster: Boolean`
* `Copyright`
* `customInfoTemplate`
* `declutter: Boolean`
* `definition`
* `dimensions`
* `dimensions_time`
* `editor` - object of type
  * `editable: Boolean`
* `enableProxy: Boolean`
* _`events-suspended`_ (readonly)
* `exclusive: Boolean`
* `featureInfoLang`
* `from_composition`
* `getFeatureInfoTarget`
* `hsFilters`
* _`hsOriginalStyle`_ (readonly)
* _`hs-layman-synchronizing`_ (readonly)
* `img`
* `info_format`
* `inlineLegend: Boolean`
* `Layer`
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