# Save the map

The Save Map panel is used to save map composition data to the Layman data server, grant access rights for other users, and specify author information. The user can also modify the composition extent values and choose which layers to include or exclude before saving. The result composition can also be downloaded as JSON file.

[[/img/save-map.png|Save map panel]]

# Author information

[[/img/save-map-author.png|Save map author information]]

# Download composition

[[/img/save-map-download.png|Download the map composition]]

# Enable/disable

```
import {HsConfig} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsConfig: HsConfig) {
    this.HsConfig.update({
      panelsEnabled: {
        saveMap: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsSaveMapModule import:
```
import {HsSaveMapModule} from 'hslayers-ng';
@NgModule({
  imports: [HsSaveMapModule],
})
export class YourAppModule {}
```

Add HsSaveMapComponent component:
```
import {HsLayoutService, HsSaveMapComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsSaveMapComponent, {});
  }
}
```