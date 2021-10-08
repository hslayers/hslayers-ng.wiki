# Trip planner

[[/img/trip-planner.png|Trip planner panel]]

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
        tripPlanner: true //(false by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsTripPlannerModule import:
```
import {HsTripPlannerModule} from 'hslayers-ng';
@NgModule({
  imports: [HsTripPlannerModule],
})
export class YourAppModule {}
```

Add HsTripPlannerComponent component:
```
import {HsLayoutService, HsTripPlannerComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsTripPlannerComponent, {});
  }
}
```