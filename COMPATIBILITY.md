# Compatibility Matrix

| Release | Minimum NetBox Version | Maximum NetBox Version | Tested with |
|---------|------------------------|------------------------|-------------|
| 0.1.0   | 4.7.0                  | 4.7.x                  | 4.7.7       |

The [NetBox integration workflow](.github/workflows/netbox.yml) runs the plugin's tests in a
throwaway NetBox for the pinned release above and for the latest `netboxcommunity/netbox`
image, nightly and on every pull request. It installs
[ictdesigntools](https://github.com/eronlloyd/ictdesigntools) alongside the plugin and loads one
of its GPU cluster builds through the REST API with the plugin loaded.
