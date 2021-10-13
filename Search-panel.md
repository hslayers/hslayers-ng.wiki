# Search results

[[/img/search.png|Search panel]]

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
        search: true //(false by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsSearchModule import:
```
import {HsSearchModule} from 'hslayers-ng';
@NgModule({
  imports: [HsSearchModule],
})
export class YourAppModule {}
```

Add HsSearchComponent component:
```
import {HsLayoutService, HsSearchComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsSearchComponent, {});
  }
}
```