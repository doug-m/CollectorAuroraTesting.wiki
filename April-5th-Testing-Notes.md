## Known Issues

This is a high level issue list of issues with the current test build of Collector (Aurora) - Build 2203

### Offline

- Downloading an offline area will fail with the following basemaps
   - World Topographic
   - Terrain With Labels

### App Integration

- If testing app integration, ensure that Collector is not installed on the device at the same time.  If both apps are installed the behavior will be indeterminate when the URL scheme is launched.