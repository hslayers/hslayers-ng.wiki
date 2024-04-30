# Save the map

The Save Map panel is used to save map composition data to the Layman data server, grant access rights for other users, and specify author information. The user can also modify the composition extent values and choose which layers to include or exclude before saving. The result composition can also be downloaded as JSON file.

[[/img/save-map.png|Save map panel]]

# Config parameters

List of useful config parameters for the save map panel can be found here:

[project_name](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#project_name)

[advancedForm](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#advancedForm)

[hostname](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#hostname)

[hostname.status_manager](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#hostnamestatus_manager)

[hostname.status_manager.url](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#hostnamestatus_managerurl)

[hostname.user.url](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#hostnameuserurl)

[hostname.default](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#hostnamedefault)

[hostname.default.url](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#hostnamedefaulturl)

[status_manager_url](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#status_manager_url)

# Author information

[[/img/save-map-author.png|Save map author information]]

# Download composition

[[/img/save-map-download.png|Download the map composition]]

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
        saveMap: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsSaveMapModule import:
```
import {HsSaveMapModule} from 'hslayers-ng/components/save-map';
@NgModule({
  imports: [HsSaveMapModule],
})
export class YourAppModule {}
```

Add HsSaveMapComponent component:
```
import {HsSaveMapModule} from 'hslayers-ng/components/save-map';
import {HsLayoutService } from 'hslayers-ng/core';

@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsSaveMapComponent, {});
  }
}
```