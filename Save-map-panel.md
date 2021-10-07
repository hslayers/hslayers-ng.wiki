# Save the map

[[/img/save-map.png|Save map panel]]

# Author information

[[/img/save-map-author.png|Save map author information]]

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