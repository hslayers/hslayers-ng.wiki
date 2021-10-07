# Drawing tools

[[/img/draw.png|Draw panel]]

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
        draw: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsDrawModule import:
```
import {HsDrawModule} from 'hslayers-ng';
@NgModule({
  imports: [HsDrawModule],
})
export class YourAppModule {}
```

Add HsDrawComponent component:
```
import {HsLayoutService, HsDrawComponent } from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsDrawComponent, {});
  }
}
```