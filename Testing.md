# Unit tests
The HSLayers-NG app comes preconfigured with unit tests. These are written in [Jasmine](https://github.com/jasmine/jasmine), which we run with the [Karma Test Runner](https://github.com/karma-runner/karma). We provide a Karma configuration file to run them.

* the configuration can be found at `test/karma.conf.js`
* the unit tests are found in `test/unit/` and also in component's directories as `*.spec.js` files.

The easiest way to run the unit tests is to use the supplied npm script:

```
npm run test
```

or with live reloading

```
npm run test-watch
```

# End-to-End (e2e) tests
HSLayers-NG use [Protractor](https://www.protractortest.org) for e2e testing.