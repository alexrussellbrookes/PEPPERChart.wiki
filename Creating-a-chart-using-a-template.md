PEPPERChart allows users to create standard chart types using chart templates. Templates are supplied for line charts, area charts, scatter plots, bar charts, bubble charts and pie charts. Each chart is created and added to the **ChartHolder** as described [above](https://github.com/alexrussellbrookes/PEPPERChart/wiki/Creating-and-Loading-a-Chart-Design).

There are a number of parameters common to all chart templates. Each chart template requires a **ChartModel** variable to be supplied as a parameter. The **ChartModel** classes contain a standardized pattern for the data structures and formatting of each chart template. These classes are not manipulated directly by the user. A new **ChartModel** object is simply supplied as a parameter to the chart’s constructor. The **ChartModelMono** is used by pie charts alone; the **ChartModelBi** is used by all charting types using bivariate (x and y) data; and the **ChartModelMult** is used by bar charts, which may contain several y coordinates for each x coordinate.

# Supplying charts with data

Naturally, each chart template must be supplied with data. The charting library handles data in JSON form, making use of Android’s JSONArray class to ensure correctness. The names of the variables in the JSONArray are supplied to the chart constructor as further parameters. The JSON data should be arranged in a standard form, depending on the kind of chart. There are three data forms:
1. Proportional data for pie charts
2. Bivariate data for line charts, area charts and scatter plots 
3. Multivariate data for bar charts and bubble charts

The first two data forms always follow the same form. There are, however, two different forms for multivariate data. Let us review each of them one by one.

## Proportional data
Suppose we wanted to create a pie chart to represent a region’s consumption of fruit, with each’s fruit share of the total consumption. We would use a JSON array in the following form:
```javascript
[{"fruit": "oranges", "percentage": 21}, ... {"fruit": "apples", "percentage": 18}]
```
The pie chart’s constructor needs to be called with the String `"fruit"` as the labelName parameter and `"percentage"` as the valueName parameter. Strictly speaking, only the values are needed to draw the pie chart, but giving each value a label allows the user to learn which entities have a particular share of the total. Instead of adding labels directly onto the sections of the pie, users may create a legend alongside the pie chart.

## Bivariate data
Bivariate data follows a similar form. If we were creating a line chart with a list of dates and stock prices, we might call the constructor with a JSON array resembling the following:
```javascript
[{"date": "1/3/2007 9:00", "price": 95}, ... {"date": "31/12/2007 9:00", "price": 195}]
```
We would then supply the line chart’s constructor with `"date"` as the xDataName parameter and `"price"` as the yDataName parameter. These parameters tell the chart how to access the data from the JSON array and let it know which variable will supply the x-coordinate and which the y-coordinate. Note that all the chart types using bivariate data can take either time entries or numerical entries for their x-coordinates. The result of the data inputs for this example would look something like this:
![](https://github.com/alexrussellbrookes/PEPPERChart/blob/master/images/StocksBlue.jpg)

## Multivariate data: Bar charts
The bar chart takes one JSON object per bar. The variable names are supplied as parameters to a **ChartModelMult** object. The xDataName parameter tells the ChartModel which variable each bar represents. A String array object is used as the identifier for each variable represented as a section of the stacked bar. For example, a stacked bar chart showing the gender breakdown within several professions in the UK would take a JSON array in the following form:
```javascript
[{"profession": "IT", "Men": 768, "Women": 155}, ... {"profession": "Teaching", "Men": 500, "Women": 1056}]
```
The String `"profession"` serves as the xDataName parameter. It lets the chart know the variable name for each data item’s identifier. Because a bar chart displays categorical data along the x-axis, its must take String values for its xData field.The String array keys contains `"Men"` and `"Women"`. These are the two variables which will appear as sections of the bar. The result looks like this:

![](https://github.com/alexrussellbrookes/PEPPERChart/blob/master/images/EmployeesFinal.jpg)

## Multivariate data: Bubble charts
A bubble chart takes three variables. As with bivariate chart types, it takes a x- and y-coordinate to position the bubble on the chart. It also takes a third variable which indicates the radius of each bubble. A chart illustrating the relationship between the planets’ distance from the sun and the length of their orbit (simultaneously illustrating their diameter) would take a JSON array like this:
```javascript
[{"planet": "Mercury", "diameter": 4876, "orbit": 88, "distance": 57.9}, ... {"planet": "Mars", "diameter": 6792, "orbit": 687, "distance": 227.9}]
```
The bubble chart constructor takes "distance" as its xDataType parameter, "orbit" as its yDataType parameter and "diameter" as its zDataType parameter. The zDataType tells the chart which variable will be used to assign the radius of the bubbles. As with the pie chart, it would be possible to display a bubble chart without a label field for each item, but this would not be helpful for the viewer. In order to set a label on each planet, the user would call the `setLabel()` method with `"planet"` as a parameter. The result would resemble this:

![](https://github.com/alexrussellbrookes/PEPPERChart/blob/master/images/BubbleLabels.jpg)

## Using time and date data
Datetime data can be used for values presented on the xAxis. Dates and times must be supplied as a String in the form:
`dd-mm-YY HH:MM`.
- `dd` is the day of the month as a decimal number [01,31]
- `mm` is the month as a decimal number [01,12]
- `YY` is the year with century as a decimal number
- `HH` is the hour (24-hour clock) as a decimal number [00,23] 
- `MM` is the minute as a decimal number [00,59]

## Convenience methods for assembling JSON time-date data
The library contains two convenience methods in the **ChartUtils** class for assembling time-date data for use with the library. Calling the `getJSONDate()` method with a date-time value in long form and a String to identify the field name will create a JSONObject with the time data correctly formatted. (The long value represents the number of milliseconds since the standard base time, according to the model of the java.util.Date class). The resulting JSONObject can then be joined with a double value and its String identifier to form a x and y-value tuple that can be supplied to the library as time series data.

Example code to create a tuple with date and stock price:
```java
JSONArray dateArray = new JSONArray();
Date date = dataRep.getDate();
JSONObject dateObject = ChartUtils.getJSONDate("date", date.getTime());
JSONObject dateTuple = getJSONDateTuple(dateObject, "price", 12.50);
dateArray.put(dateTuple);
```