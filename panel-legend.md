[[/img/legends.png|Legend panel]]

Add HsLegendModule module import:
```
import {HsLegendModule} from 'hslayers-ng';
@NgModule({
  imports: [HsLegendModule],
})
export class YourAppModule {}
```

Add HsLegendPanel component:
```
import {HsLayoutService, HsLegendComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsLegendComponent, {});
  }
}
```
