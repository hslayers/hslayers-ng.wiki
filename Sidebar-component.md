# Sidebar

[[/img/sidebar.png|Sidebar component]]

# Config parameters

List of useful config parameters for the sidebar component can be found here:

[sidebarClosed](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#sidebarClosed)

[sidebarPosition](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#sidebarPosition)

[language](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#language)

[componentsEnabled](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#componentsEnabled)

[panelsEnabled](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#panelsEnabled)

[sidebarToggleable](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#sidebarToggleable)

[pureMap](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#pureMap)

[sizeMode](https://github.com/hslayers/hslayers-ng/wiki/Config-parameters#sizeMode)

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
      componentsEnabled: {
        guiOverlay: true, //(true by default)
        sidebar: true //(true by default)
      },
      sidebarPosition: 'right', ('right' by default),
      pureMap: false (false by default)
    });
  }
}
```