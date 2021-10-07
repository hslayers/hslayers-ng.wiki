# Available composition catalogue

[[/img/compositions.png|Compositions panel]]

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
        composition_browser: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsCompositionsModule import:
```
import {HsCompositionsModule} from 'hslayers-ng';
@NgModule({
  imports: [HsCompositionsModule],
})
export class YourAppModule {}
```

Add HsCompositionsComponent component:
```
import {HsLayoutService, HsCompositionsComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsCompositionsComponent, {});
  }
}
```