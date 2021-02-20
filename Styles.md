HSLayers-NG uses SASS in a SCSS form for style definition.

[Bootstrap](https://getbootstrap.com/) is used for styling of the components. However, only a subset of Bootstrap styles is included in our SCSS styles by default. Refer to [app.scss](https://github.com/hslayers/hslayers-ng/blob/develop/projects/hslayers/src/css/app.scss) to see which modules are included. If you need other Bootstrap styles in your app, you have to include them in your custom.scss along with some other critical definition modules. E.g. for usage of spinner:
```
@import "~bootstrap/scss/_functions";
@import "~bootstrap/scss/_variables";
@import "~bootstrap/scss/_mixins";
@import "~bootstrap/scss/spinners";
```

For compatible Bootstrap versions see a table in our main [README](https://github.com/hslayers/hslayers-ng/blob/develop/README.md).