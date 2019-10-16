All chart types may be updated. In order to allow a chart to be updated, the user must pass the chart constructor’s update parameter a `true` value. The charting library will then create a **ChartUpdate** object for the chart. The user must also assign the chart a String identifier using the `setChartID()` method. Assigning an identifier to a chart is generally a good practice. In order to define what is to occur during the update, the user needs access to a **ChartUpdate** object which can be obtained by calling the `getChartUpdate()` method on the **ChartHolder** object, giving the chart’s String ID as a parameter. The **ChartUpdate** object must then be assigned a String of JSON data, using the `setUpdateString()` method. The update String must contain the full data set that will be supplied to the chart (not just the new values). The data must be in the same form as before, and the variable names must remain the same, or the update will not work. Lastly, the user calls the `loadUpdate()` method on the **ChartUpdate** object in order to send the update to the **WebView**.

**Example code:**
```java
ChartUpdate chartUpdate = chartHolder.getChartUpdate("stocks");
chartUpdate.setUpdateString(newStockData);
handler.loadUpdate(chartUpdate);
```

## Update animations

Many charts have general update animations which cannot be modified by the user. Line charts, area charts and scatterplots, however, offer the user a choice of update animations, which the user may set by calling the `setAnimationType()` method on the **ChartUpdate** object. This method takes a **AnimationType** enum as a parameter. The three options are GENERAL, FADE and SLIDE. The general mode is the default setting. It does not provide any animation at all and is appropriate for updates where update animations may be distracting or confusing. The SLIDE type is designed for updates where the new data set is larger in size than the old data set. This option provides a scrolling animation which slides the new data gradually onto the chart. It is particularly useful for time series charts to represent the addition of new data as time advances. The FADE option is designed for updates where the new data set is discontinuous with the old, or where the size of the data set is significantly different. The update positions the new data on the chart and makes it appear gradually.
