# Temporal layers (Time Manager)

QWC supports WMS layers with time dimension (WMS-T) through the [`TimeManager`](../references/qwc2_plugins.md#timemanager) plugin.

![Time Manager](../images/timemanager.jpg?style=centerme)

To view and manage temporal layers in QWC, add a new time dimension, selecting appropriate temporal fields as start- and end-attributes in the QGIS Layer Properties &rarr; QGIS Server &rarr; Dimensions.

The QWC ConfigGenerator will then collect all layer dimension values and write them into the themes configuration. If your data is fast-changing, you can set `dynamicallyQueryLayerDimensions: true` at toplevel in the `config.json`, and QWC will re-query the dimension values from the QGIS Server each time it loads a theme. You can also set this setting in the [per-theme config block](../configuration/ThemesConfiguration.md#manual-theme-configuration).

The time markers functionality in the Time Manager plugin requires special `GetFeatureInfo` extensions implemented in the `qwc-ogc-service`.

*Note:*

- An end-time attribute must be specified, or else the QGIS Server won't render any feature even if the passed time dimension is greater than the start-time attribute. If your data does not have an end attribute, you can for instance create a view which adds an end attribute with value i.e. `now()` or a value far in the future.
- The QGIS Layer Properties &rarr; Temporal settings are ignored by QGIS Server and hence have no effect in QWC.

