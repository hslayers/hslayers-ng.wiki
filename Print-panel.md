# Print the map

[[/img/print.png|Print panel]]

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
        print: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsPrintModule import:
```
import {HsPrintModule} from 'hslayers-ng';
@NgModule({
  imports: [HsPrintModule],
})
export class YourAppModule {}
```

Add HsPrintComponent component:
```
import {HsLayoutService, HsPrintComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsPrintComponent, {});
  }
}
```