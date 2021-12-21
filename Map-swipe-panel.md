# Map Swipe

Map swipe panel is used for managing map layers on each side of the swipe tool. User also can change the orientation of the swipe tool from vertical to horizontal.

[[/img/map-swipe.png|Map swipe panel]]

[[/img/map-swipe-map.png|Map swipe control]]

# Config parameters

List of useful config parameters for the compositions panel can be found here:

[initialSwipeRight](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#initialSwipeRight)

[mapSwipeOrientation](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#mapSwipeOrientation)

[mapSwipeActiveOnStart](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#mapSwipeActiveOnStart)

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
        mapSwipe: true //(false by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsMapSwipeModule import:
```
import {HsMapSwipeModule} from 'hslayers-ng';
@NgModule({
  imports: [HsMapSwipeModule],
})
export class YourAppModule {}
```

Add HsMapSwipeComponent component:
```
import {HsLayoutService, HsMapSwipeComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsMapSwipeComponent, {});
  }
}
```