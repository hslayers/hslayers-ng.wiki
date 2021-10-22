# Measure toolbar

[[/img/measure-toolbar.png|Measure toolbar]]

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
      componentsEnabled: {
        toolbar: true, //(true by default)
        guiOverlay: true, //(true by default)
        measureToolbar: true, //(true by default)
      },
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

Add HsMeasureToolbarComponent component:
```
import {HsLayoutService, HsMeasureToolbarComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createOverlay(HsMeasureToolbarComponent, {});
  }
}
```