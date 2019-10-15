The library makes use of the Android **WebView** class. To create a charting visualization, the user must first create a **WebView** object and position it within the layout of an Activity or Fragment. The app must also be granted Internet permissions in its manifest file. Instructions on how to create a WebView can be found [here](https://developer.android.com/guide/webapps/webview).

Developers should be aware that a change in screen orientation (when someone, for example, turns a phone on its side) causes a running Activity to restart. An interactive visualization designed with PEPPERChart may be slow to reload and all the state changes caused by updates and user interactions will be lost. To prevent these disruptions developers must either handle an orientation change or, more simply, prevent a screen orientation change from being triggered in the first place. This can be achieved by adding the following to the manifest code of the element for the Activity: `android:screenOrientation="portrait"`.

Let’s return to the creation of a charting visualization. Two objects are required to structure the overall charting design. A **ChartHolder** object must be created to hold the charts. Various **Chart** objects may then be added to the **ChartHolder** using its `addChart()` method. These will be arranged vertically along the screen. Lastly, a **ChartViewHandler** object must be created with **WebView** and **ChartHolder** variables as parameters. The **ChartViewHandler** customizes the **WebView** and loads it when the `loadCharts()` method is called.

**Example of simple chart construction**

`WebView webView = (WebView) findViewById(R.id.webView);`<br/>
`ChartHolder chartHolder = new ChartHolder(activity);`<br/>
`AreaChart areaChart = new AreaChart(new ChartModelBi(), data, "date", "level", true, false);`<br/>
`chartHolder.addChart(areaChart);`<br/>
`ChartViewHandler handler = new ChartViewHandler(webView, chartHolder);`<br/>
`handler.loadCharts();`

