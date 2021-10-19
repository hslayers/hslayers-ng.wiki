# Catalogue

Catalogue is used for listing all available layers from different data sources, that were added to HsConfig object inside the initial Angular app component. If 'Filter by map extent' is enabled, layers will be filtered and displayed inside the list based on the view borders (extent) of the map. For additional filter options a small drop down window is available after pressing the toggle 'More'.

[[/img/add-data-catalogue.png|Add data catalogue panel]]

# Add datasources
```
this.HsConfig.update({
      datasources: [ //By default it is empty
        {
          title: 'Layman',
          url: 'http://localhost:8087',
          user: 'anonymous',
          type: 'layman',
          liferayProtocol: 'https',
        },
      ],
});
```
# Layer by URL
[[/img/add-data-url.png|Add layer by URL]]

# Layer by file upload
[[/img/add-data-file.png|Add layer by file upload]]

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
        datasource_selector: true //(true by default)
      }
    });
  }
}
```

## If not using HslayersModule containing all components 

Add HsAddDataModule import:
```
import {HsAddDataModule} from 'hslayers-ng';
@NgModule({
  imports: [HsAddDataModule],
})
export class YourAppModule {}
```

Add HsAddDataComponent component:
```
import {HsLayoutService, HsAddDataComponent} from 'hslayers-ng';
@Component({
  selector: 'your-app-component',
  templateUrl: 'your-app-component.html',
})
export class YourAppComponent {
  constructor(hsLayoutService: HsLayoutService) {
    hsLayoutService.createPanel(HsAddDataComponent, {});
  }
}
```