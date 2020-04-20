# Google Charts

A collection of macros for creating HTML files with [Google Charts](https://developers.google.com/chart).

The macros available are
|   Macro       |   Description |
| ------------- |-------------| 
|[`hz_gg_material_bar`](#hz_gg_material_bar)|Material Bar Chart|
|[`hz_gg_area`](#hz_gg_area)|Area Chart|
|[`hz_gg_bar`](#hz_gg_bar)|Bar Chart|
|[`hz_gg_bubble`](#hz_gg_bubble)|Bubble Chart|
|[`hz_gg_calendar`](#hz_gg_calendar)|Calendar Chart|
|[`hz_gg_candlestick`](#hz_gg_candlestick)|Candlestick Chart|
|[`hz_gg_column`](#hz_gg_column)|Column Chart|
|[`hz_gg_gantt`](#hz_gg_gantt)|Gantt Chart|
|[`hz_gg_geo`](#hz_gg_geo)|Geo Chart|
|[`hz_gg_line`](#hz_gg_line)|Line Chart|
|[`hz_gg_material_line`](#hz_gg_material_line)|Material Line Chart|
|[`hz_gg_material_scatter`](#hz_gg_material_scatter)|Material Scatter Chart|
|[`hz_gg_pie`](#hz_gg_pie)|Pie Chart|
|[`hz_gg_sankey`](#hz_gg_sankey)|Sankey Chart|
|[`hz_gg_scatter`](#hz_gg_scatter)|Scatter Chart|
|[`hz_gg_stepped_area`](#hz_gg_stepped_area)|Stepped Area|
|[`hz_gg_timeline`](#hz_gg_timeline)|Timeline Chart|
|[`hz_gg_treemap`](#hz_gg_treemap)|Treemap|

### Notes
> All of these macros create and deletes a table named `work.__hz__cont`. This table is created by the macros for creating macro variables.

> The column names starting with `__hz__` (example `__hz__last_option`) are special columns used in the macros and should not be used in any of the tables. 

> The options table is a column with a single column named `o`. The rows of this table forms a JSON that will be passed to Google Charts as options for the chart.

## hz_gg_material_bar

This macro creates [Google Material Bar Chart](https://developers.google.com/chart/interactive/docs/gallery/barchart#creating-material-bar-charts)

- [Example](http://haziris.org/examples/haziris-sas-.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_area

This macro creates [Google Area Chart](https://developers.google.com/chart/interactive/docs/gallery/areachart)

- [Example Area](http://haziris.org/examples/haziris-sas-hz_gg_area.html)
- [Example Area Stacked](http://haziris.org/examples/haziris-sas-hz_gg_area_stacked.html)
- [Example Area Stacked Full](http://haziris.org/examples/haziris-sas-hz_gg_area_stacked_full.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_bar

This macro creates [Google Area Chart](https://developers.google.com/chart/interactive/docs/gallery/barchart)

- [Example Bar](http://haziris.org/examples/haziris-sas-hz_gg_bar.html)
- [Example Bar Styling](http://haziris.org/examples/haziris-sas-hz_gg_bar_style.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_bubble

This macro creates [Google Bubble Chart](https://developers.google.com/chart/interactive/docs/gallery/bubblechart)

- [Example Bubble](http://haziris.org/examples/haziris-sas-hz_gg_bubble.html)
- [Example Bubble Temperature](http://haziris.org/examples/haziris-sas-hz_gg_bubble_temperature.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_calendar

This macro creates [Google Calendar Chart](https://developers.google.com/chart/interactive/docs/gallery/calendar)

- [Example Calendar](http://haziris.org/examples/haziris-sas-hz_gg_calendar.html)
- [Example Calendar - Stocks](http://haziris.org/examples/haziris-sas-hz_gg_calendar_stocks.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_candlestick

This macro creates [Google Candlestick Chart](https://developers.google.com/chart/interactive/docs/gallery/candlestickchart)

- [Example Candlestick](http://haziris.org/examples/haziris-sas-hz_gg_candlestick.html)
- [Example Candlestick Waterfall](http://haziris.org/examples/haziris-sas-hz_gg_candlestick_waterfall.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_column

This macro creates [Google Column Chart](https://developers.google.com/chart/interactive/docs/gallery/columnchart)

- [Example Column](http://haziris.org/examples/haziris-sas-hz_gg_column.html)
- [Example Column - Piesales](http://haziris.org/examples/haziris-sas-hz_gg_column_piesales.html)
- [Example Column Grouped](http://haziris.org/examples/haziris-sas-hz_gg_column_grouped.html)
- [Example Column Grouped - PieSales](http://haziris.org/examples/haziris-sas-hz_gg_column_piesales_grouped.html)
- [Example Column Stacked](http://haziris.org/examples/haziris-sas-hz_gg_column_stacked.html)
- [Example Column Stacked - PieSales](http://haziris.org/examples/haziris-sas-hz_gg_column_piesales_stacked.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_gantt

This macro creates [Google Gantt Chart](https://developers.google.com/chart/interactive/docs/gallery/ganttchart)

- [Example Gantt](http://haziris.org/examples/haziris-sas-hz_gg_gantt.html)
- [Example Gantt Grouping](http://haziris.org/examples/haziris-sas-hz_gg_gantt_grouping.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_geo

This macro creates [Google Geo Chart](https://developers.google.com/chart/interactive/docs/gallery/geochart)

- [Example Geo](http://haziris.org/examples/haziris-sas-hz_gg_geo.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_line

This macro creates [Google Line Chart](https://developers.google.com/chart/interactive/docs/gallery/linechart)

- [Example Line](http://haziris.org/examples/haziris-sas-hz_gg_line.html)
- [Example Interval](http://haziris.org/examples/haziris-sas-hz_gg_line_interval.html)
- [Example Interval Area](http://haziris.org/examples/haziris-sas-hz_gg_line_interval_area.html)
- [Example Terndlines](http://haziris.org/examples/haziris-sas-hz_gg_line_trendlines.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|
|intervals|List of columns to be used for intervals|

## hz_gg_material_line

This macro creates [Google Material Line Chart](https://developers.google.com/chart/interactive/docs/gallery/linechart#creating-material-line-charts)

- [Example Material Line](http://haziris.org/examples/haziris-sas-hz_gg_material_line.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_material_scatter

This macro creates [Google Material Scatter Chart](https://developers.google.com/chart/interactive/docs/gallery/scatterchart#creating-material-scatter-charts)

- [Example ](http://haziris.org/examples/haziris-sas-hz_gg_material_scatter.html)
- [Example Dual Y Axis](http://haziris.org/examples/haziris-sas-hz_gg_material_scatter_dual_y.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_pie

This macro creates [Google Pie Chart](https://developers.google.com/chart/interactive/docs/gallery/piechart)

- [Example Pie](http://haziris.org/examples/haziris-sas-hz_gg_pie.html)
- [Example 3D Pie](http://haziris.org/examples/haziris-sas-hz_gg_pie_3d.html)
- [Example Doughnut](http://haziris.org/examples/haziris-sas-hz_gg_pie_donut.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_sankey

This macro creates [Google Sankey Chart](https://developers.google.com/chart/interactive/docs/gallery/sankey)

- [Example](http://haziris.org/examples/haziris-sas-hz_gg_sankey.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_scatter

This macro creates [Google Scatter Chart](https://developers.google.com/chart/interactive/docs/gallery/scatterchart)

- [Example](http://haziris.org/examples/haziris-sas-hz_gg_scatter.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|
|previous|Table for previous data for a diff chart|

## hz_gg_stepped_area

This macro creates [Google Stepped Area Chart](https://developers.google.com/chart/interactive/docs/gallery/steppedareachart)

- [Example](http://haziris.org/examples/haziris-sas-hz_gg_stepped_area.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_timeline

This macro creates [Google Timeline Chart](https://developers.google.com/chart/interactive/docs/gallery/timeline)

- [Example](http://haziris.org/examples/haziris-sas-hz_gg_timeline.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|

## hz_gg_treemap

This macro creates [Google Treemap Chart](https://developers.google.com/chart/interactive/docs/gallery/treemap)

- [Example](http://haziris.org/examples/haziris-sas-hz_gg_treemap.html)

|Parameter|Description|
|---|---|
|intable|Table containing data|
|outfile|output HTML file name|
|options|Table containing options for the Chart|
