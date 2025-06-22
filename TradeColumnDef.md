# TradeColumnDef 
The TradeColumnDef is used to define regular columns that can be selected and shown in the trade window. Callback handlers are used to provide references to C# functions to supply functionality to the column.

Below, you will find a list and short description of all the members supported by the column definition.

## Members
```xml
	<DynamicTradeInterface.Defs.TradeColumnDef>
		<defName>columnDefName</defName>
		<label>column header</label>
		<description>Column description shown in column selection</description>
		<showCaption>true</showCaption>
		<callbackHandler>My.Namespace:Method</callbackHandler>
		<orderValueCallbackHandler>My.Namespace:Method</orderValueCallbackHandler>
		<searchValueCallbackHandler>My.Namespace:Method</searchValueCallbackHandler>
		<postOpenCallbackHandler>My.Namespace:Method</postOpenCallbackHandler>
		<postClosedCallbackHandler>My.Namespace:Method</postClosedCallbackHandler>
		<defaultWidth>100</defaultWidth>
		<defaultVisible>true</defaultVisible>
		<tooltip>Tooltip shown when hovering over the column header</tooltip>
		<initialSort>Descending</initialSort>
	</DynamicTradeInterface.Defs.TradeColumnDef>
```
XSD schema can be found [here](https://github.com/Zeracronius/DynamicTradeInterface/blob/master/1.6/Schemas/TradeColumnDef.xsd).

### callbackHandler
Colon-based method identifier string for method called when column is drawn. Required.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnButtons.cs#L99)

### orderValueCallbackHandler
Colon-based method identifier string for method to allow rows to be sorted by this column. Optional.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnCaption.cs#L128)

### searchValueCallbackHandler 
Colon-based method identifier string for method to allow this column to provide rows with additional searchable strings. Optional.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnCategory.cs#L96)

### postOpenCallbackHandler 
Colon-based method identifier string for method called right after the trade window has been opened. Can be used to cache data. Optional.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnButtons.cs#L41)

### postClosedCallbackHandler 
Colon-based method identifier string for method called right after the trade window has been closed. Can be used to clean up cached data. Optional.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnButtons.cs#L92)

### defaultWidth
Initial column width, default is 100.

### defaultVisible
Whether or not the column should be automatically added to visible columns. Default is true.

### showCaption
Whether the label should be shown in the column header. Default is true.

### tooltip
If set then this is shown as a tooltip on column header, otherwise label is used. Optional

### initialSort
The direction the column will sort by on first click. default is Descending.