## Known Issues

This is a high level issue list of issues with the current test build of Collector (Aurora) - Build 2203

### Offline

- If testing in Airplane mode, you will need to open the map prior to turning on Airplane mode.
- Downloading an offline area will fail with the following basemaps
   - World Topographic (vector tiles)
   - Terrain With Labels (vector tiles)
- Maps with vector tile layers will not be shown as being able to be taken offline

**Workaround:** Add tag `Offline-Ready` to the web map.  Before doing so, ensure that your feature layers support Sync, and raster and vector tile layers support Export. 

### App Integration

- If testing app integration, ensure that Collector is not installed on the device at the same time.  If both apps are installed the behavior will be indeterminate when the URL scheme is launched.