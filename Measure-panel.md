# Measurements

The user can quickly get calculations for different zones or routes using the measurement panel. To start using this tool, the user must click on the measurement toolbar button. The user can mark routes or geometric shapes on the map and obtain the corresponding measurements in the measurement panel, in the form of a list.


[[/img/measure.png|Measure panel]]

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
        measure: true //(false by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsMeasureModule import:
```
import {HsMeasureModule} from 'hslayers-ng';
@NgModule({
  imports: [HsMeasureModule],
})
export class YourAppModule {}
```

Add HsMeasureComponent component:
```
import {HsLayoutService, HsMeasureComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsMeasureComponent, {});
  }
}
```