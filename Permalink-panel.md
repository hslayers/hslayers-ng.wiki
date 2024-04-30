# Share map

The sharing panel allows the user to share the map as a simple image, obtained by copying the map view, or as an permalink, preserving the layers and structure of the map composition, allowing another user to further process the map. Sharing is also instantly available on a variety of social networks, such as Twitter, Skype, Facebook, and more.

[[/img/share-map.png|Share map (permalink) panel]]

# Config parameters

List of useful config parameters for the permalink panel can be found here:

[default_layers](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#default_layers)

[permalinkLocation](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#permalinkLocation)

[permalinkLocation.origin](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#permalinklocationorigin)

[permalinkLocation.pathname](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#permalinkLocationpathname)

[project_name](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#project_name)

[social_hashtag](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#social_hashtag)

# Enable/disable

```
import {HsConfig} from 'hslayers-ng/config';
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
import {HsShareModule} from 'hslayers-ng/components/share';
@NgModule({
  imports: [HsShareModule],
})
export class YourAppModule {}
```

Add HsShareComponent component:
```
import {HsShareModule} from 'hslayers-ng/components/share';
import {HsLayoutService } from 'hslayers-ng/core';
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