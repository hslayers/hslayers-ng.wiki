# Catalogue

[[/img/add-data-catalogue.png|Add data catalogue panel]]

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