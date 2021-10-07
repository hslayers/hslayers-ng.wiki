# Share map

[[/img/share-map.png|Share map (permalink) panel]]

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
        permalink: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsShareModule import:
```
import {HsShareModule} from 'hslayers-ng';
@NgModule({
  imports: [HsShareModule],
})
export class YourAppModule {}
```

Add HsShareComponent component:
```
import {HsLayoutService, HsShareComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsShareComponent, {});
  }
}
```