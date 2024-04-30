[[/img/editor.png|Layer editor panel]]

Layer editor is a component in [HsLayerManagerModule](Layer-manager#if-not-using-hslayersmodule-containing-all-components) and is nested under [LayerMangerComponent](https://github.com/hslayers/hslayers-ng/wiki/Layer-manager). 
It lets you edit the currently selected layer from the list provided by layer manager:
+ Rename layer
+ Set layers dimensions used in [WMS](https://openlayers.org/en/latest/apidoc/module-ol_source_ImageWMS-ImageWMS.html#updateParams), [WMTS](https://openlayers.org/en/latest/apidoc/module-ol_source_WMTS-WMTS.html#getDimensions), [XYZ](https://openlayers.org/en/latest/apidoc/module-ol_source_XYZ-XYZ.html#setUrl) requests through dimension widget.
+ Display layers legend using legend widget
+ Zoom to layers extent
+ Delete layer from map

Several widgets (sub-components) exist to manage/display info about layer and the widget list can be extended using `hsLayerEditorWidgetContainerService`. 

The widgets provided by hslayers-ng are:
+ HsTypeWidgetComponent - Displays layer type and service URL if possible
+ HsMetadataWidgetComponent - Displays link to metadata and abstract (description) of layer
+ HsLegendWidgetComponent - Legend graphics provided by WMS service, hardcoded URL or generated from OL styles in case of vector layer. Uses [HsLegendComponent](Legend-panel) under the hood.
+ HsLayerEditorDimensionsComponent - Specify dimensions in the form of dropdowns for lists or datetime pickers for `time` dimension.
+ HsOpacityWidgetComponent - Slider to control opacity of the layer

New widgets can be created by extending `HsLayerEditorWidgetBaseComponent` class or implementing `HsPanelComponent` interface and providing your own html template.
The widget can be added to the DOM by:
```
import {HsLayerEditorWidgetContainerService} from 'hslayers-ng/components/layer-manager';
...
this.hsLayerEditorWidgetContainerService.create(
    HsYourWidgetComponent,
    {}
);
```