All of the charts share methods for modifying the width and height of the chart, the margins, etc. The standard chart dimensions are 960 pixels by 500 pixels, i.e. appropriate for a screen size larger than an Android device’s. The Android **WebView** automatically rescales these values to density independent pixels. Further details for modifying the size and aesthetics of all the charts will be found in the [Javadoc](https://javadoc.jitpack.io/com/github/alexrussellbrookes/PEPPERChart/v1.1/javadoc/) for the library.

The user may wish to customize the scales of the chart. This is especially useful if a chart mark "overflows" the area defined by the axes. The `setYDomainSpec()` method allows the user to enter a double array with two values, defining the limits of the y domain.

## Line charts, Area charts, Scatter plots

All these chart types provide special scope for user interaction. Using the `setZoom()` method, users can allow the user to zoom and brush the chart. For line charts and area charts, users can choose to include data points on the chart. These can be tapped to reveal information about the data point. Labels can be added to the text pop-ups by using the `setXAxisLabel()` and `setYAxisLabel()` methods. An example of a zoomed line graph with a data point selected is shown below:

![](https://github.com/alexrussellbrookes/PEPPERChart/blob/master/images/StocksZoomed.png)

The chart adopts a context and focus schema: the entire data series is displayed in the context at the bottom of the chart. The grey rectangle denotes the portion of the data series that is displayed in the focus section above.