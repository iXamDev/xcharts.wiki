## LineChartView

`LineChartView` allows you to display point-base chart with various style customization. Out of box supports selection. This chart requires only a `IPointDataSource` datasource to work.

### Datasource

If you need to display static data, you can use `IndexValueDataSource`, this only requires a set of values that will be displayed.
For more complex scenario use `PointEntryChartDataSource<T>`. It uses your DataModel to display on chart. It can be useful when handling items selection.

### Sizing

LineChartView determines content width depending on the number of entries and property `SpaceBetweenPoints` (100 by default). Content height is equal to _View_ height.

### Axis ranges

To fit all the records on the chart, you need to set the size of the axes. `IAxisRangeProvider` is responsible for that. By default, two range providers are available: 
 * `OffsetAxisRangeProvider` for shifting the axis minimum and maximum by the specified offset. 
 * `MultiplierAxisRangeProvider` multiplies the axis minimum and maximum by the specified constants.

### Style

Render control layout style. By default `LineChartView` uses `PointRender`, which has `Style`.

```csharp
var render = LineChartView.PointRender as PointRender;

render.Style.MarkerStyle.Type = XCharts.iOS.Models.Styles.MarkerStyle.MarkerType.Rect;

render.Style.TextStyle.Offset = new CoreGraphics.CGPoint(5, 0);

render.Style.TextStyle.Position = XCharts.iOS.Models.Styles.Position.Right | XCharts.iOS.Models.Styles.Position.Top;

render.Style.MarkerStyle.Size = new CoreGraphics.CGSize(6, 6);

render.Style.HighlightMarkerStyle.Size = new CoreGraphics.CGSize(10, 10);

render.Style.HighlightTextStyle.Color = UIColor.DarkGray;

render.Style.HighlightTextStyle.Offset = new CoreGraphics.CGPoint(0, -5);

render.Style.HighlightTextStyle.Position = XCharts.iOS.Models.Styles.Position.CenterHorizontal | XCharts.iOS.Models.Styles.Position.Top;
```