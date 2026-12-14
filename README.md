# magedock/magedock

Part of [MageDock](https://magedock.app), the admin app for Magento 2 stores on iOS and Android.

Meta package: requires every MageDock module, so a store installs them all with one line.

```bash
composer require magedock/magedock
bin/magento setup:upgrade
```

Its version moves with the modules: each release allows the module versions it was tested with (same minor version). To install
only some modules, require them one by one instead (for example `magedock/module-config`). A store that
removed Magento_Review or Magento_Newsletter can't use the meta package, because MageDock_Reviews and
MageDock_Newsletter need those modules.

## License

[OSL-3.0](LICENSE.txt)
