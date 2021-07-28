HSLayes-NG versions 1 and 2 used [Webpack](https://webpack.js.org/) to create distributable bundles. HSLayers-NG version 3 and above uses [Angular CLI](https://cli.angular.io/). **If you still use HSLayers-NG version 2 or lower, refer to [[Building with webpack]]**.

For building with Angular CLI, you have to specify an [angular.json](https://github.com/hslayers/hslayers-ng/blob/develop/angular.json) file and a [tsconfig.json](https://github.com/hslayers/hslayers-ng/blob/develop/projects/test-app/tsconfig.app.json) file. Refer to some example files how to set them up.

If your dependencies are set up correctly to satisfy the hslayers-ng's peerDependencies, then you can simply run:

`ng build`