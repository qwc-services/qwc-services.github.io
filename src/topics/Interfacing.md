# Interfacing with other applications

QWC offers a number of options to interface it with other applications.

## URL parameters <a name="url-parameters"></a>

The following parameters can appear in the URL of the QWC application:

- `t`: The active theme
- `l`: The layers in the map, see below.
- `bl`: The visible background layer
- `e`: The visible extent
- `c`: The center of the visible extent
- `s`: The current scale
- `crs`: The CRS of extent/center coordinates
- `hc`: If `c` is specified and `hc` is `true` or `1`, a marker is set at `c` when starting the application. Note: requires the `StartupMarkerPlugin` plugin to be active.
- `ic`: If `c` is specified and `ic` is `true` or `1`, a marker is set at `c` when starting the application.
- `st`: The search text
- `hp`, `hf`: Startup highlight parameters used in conjunction with the `qwc-fulltext-search-service`, see below.
- `f`: A filter configuration, see [Map filtering](./MapFilter.md).
- `if`: Features to identify on startup, see below.
- `task`: Task to automatically activate on application start, i.e `task={"key":"LayerTree"}`, `task={"key":"Measure","mode":"Polygon"}` or `task={"key":"Editing","data":{"layer":"qwc_demo#edit_polygons","feature":3}}`. Takes precedence over the theme configuration and global configuration parameters `startupTask`.
- `localConfig`: Override the name of the loaded config file, i.e. to load `myconfig.json` instead of the default `config.json`, pass `localConfig=myconfig`.
- `v`: Which view to load: `2d` for the 2D view, `3d` for the fullscreen 3D view, `3d2d` for the split-screen 3D/2D view, `oblique` for the oblique view.
- `v3d`: The 3D view, as `camera_x,camera_y,camera_z,target_x,target_y,target_z,h`, where `camera` is the camera position, `target` the scene target ("look at") position. If `h` is specified and non-zero, a first-person-view is assumed and `h` denotes the height above terrain of the camera.
- `bl3d`: The visible background layer in the 3D view.

The `l` parameter lists all layers in the map (redlining and background layers) as a comma separated list of entries of the form
```text
<layername>[<transparency>]{<style>}!-
```
where

- `layername` is the WMS name of a theme layer or group, or an external layer resource string in the format
    ```text
    <wms|wfs>:<service_url>#<layername>
    ```
    for external layers, i.e. `wms:https://wms.geo.admin.ch/?#ch.are.bauzonen`.

- `<transparency>` denotes the layer transparency, betwen 0 and 100. If the `[<transparency>]` portion is omitted, the layer is fully opaque.
- `<style>` denotes the layer style name. If the `{<style>}` portion is omitted, the style named `default` will be used, if one exists, or the first available style otherwise.
- `!` denotes that the layer is invisible (i.e. unchecked in the layer tree). If omitted, the layer is visible.
- `-` denotes that the layer is omitted from the querylayer (relevant in particular if `allowSelectIdentifyableLayers` is set in the [`LayerTree` configuration](../references/qwc2_plugins.md#layertree)).

The `l` parameter can contain a `*` wildcard entry, in which case it restores all layers with the default configuration as defined in the theme, overriding just the configurations which are explicitly specified in the other entires. If a wildcard entry is specified, the ordering of entries in the `l` parameter is ignored.

*Note*: If group name is specified instead of the layer name, QWC will automatically resolve this to all layer names contained in that group, and will apply transparency and visibility settings as specified for the group.

The `urlPositionFormat` parameter in `config.json` determines whether the extent or the center and scale appears in the URL.

The `urlPositionCrs` parameter in `config.json` determines the projection to use for the extent resp. center coordinates in the URL. By default the map projection of the current theme is used. If `urlPositionCrs` is equal to the map projection, the `crs` parameter is omitted in the URL.

### Highlight feature on startup

If a search text passed via `st` results in a unique result, the viewer automatically zooms to this result on startup. If the search result does not provide a bounding box, the `minScale` defined in the `searchOptions` of the `TopBar` configuration in `config.json` is used.

When using the `qwc-fulltext-search-service`, you can hightlight a feature on startup as follows:

- Either specify `hp=<facet_name>&hf=<filter_expr>`
- Or specify `st=<filter_expr>&hp=<facet_name>`

See [Fulltext search](Search.md#fulltext-search) for more details.

### Identify features on startup

You can identify features by attribute on startup by specifying an `if` URL-parameter with a JSON-serialized string as follows:

```
if={"<layer>": <data_service_filter_expression>, ...}
```

The value is the same layer to expression mapping as the `filter` of a predefined map filter, see [Map filtering](./MapFilter.md) for the expression format. `<layer>` is the WMS name of a theme layer, optionally prefixed with the WMS name of the theme as `<theme_wms_name>#<layer>`. The prefixed form is required if multiple WMS layers in the map expose the same layer name.

Example, identifying three countries by name:

```
?t=qwc_demo&if={"countries":["name","IN",["Germany","Austria","Poland"]]}
```

Features of multiple layers can be identified at once:

```
?t=qwc_demo&if={"countries":["name","=","France"],"country_names":["name","=","France"]}
```

The matching features are queried via WMS GetFeatureInfo, listed in the identify results window and highlighted on the map, and the map is zoomed to the combined extent of the results.

Notes:

- Use `=` with a single value and `IN` with a list of values. The operator must match the value, an expression like `["name", "=", ["France", "Italy"]]` is rejected by QGIS Server.
- The queried layers must be visible and queryable when the application starts, and the theme `identifyTool` must be `Identify`.
- If a startup filter is specified via `f`, the filter of the affected layers is combined with the identify filter, so that no feature which the map filter hides is identified.
- The number of returned features per layer is limited by `feature_count` resp. `region_feature_count` of the `Identify` plugin `params` configuration.
- The theme configuration must provide the WMS name of the theme, which is the case for themes generated by the `qwc-config-generator`.
- The parameter is removed from the URL once it has been handled.

## Launching external websites

QWC menu entries can be configured to launch external websites as described in [opening external websites](../configuration/ViewerConfiguration.md#opening-external-websites).

## Javascript API

The `API` plugin exposes many application actions via the `window.qwc2` object and makes them accessible for external applications. See [API plugin reference](../references/qwc2_plugins.md#api) for more details.

See [api_examples.js](https://github.com/qgis/qwc2-demo-app/blob/master/static/api_examples.js) for some concrete examples.

## `postMessage API`

The `API` plugin also exposes the JS API via `postMessage` for cross-origin calls between a parent window and a child QWC iframe. See [API plugin reference](../references/qwc2_plugins.md#api) for more details.
