# Share map

The sharing panel allows the user to share the map as a simple image, obtained by copying the map view, or as an permalink, preserving the layers and structure of the map composition, allowing another user to further process the map. Sharing is also instantly available on a variety of social networks, such as Twitter, Skype, Facebook, and more.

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