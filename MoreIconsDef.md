MoreIconsDef is used to define icon providers used to generate the icons shown by the MoreIcons column.

Each def is called for every row in the trading list. It is up to the def to only return the icons relevant for the given row. It allows returning a tuple of a texture, tooltip and colour.

```xml
	<DynamicTradeInterface.Defs.MoreIconsDef>
		<defName>defname</defName>
		<getIconsCallbackHandler>My.Namespace:Method</getIconsCallbackHandler>
		<searchValueCallbackHandler>My.Namespace:Method</searchValueCallbackHandler>
	</DynamicTradeInterface.Defs.MoreIconsDef>
```
XSD schema can be found [here](https://github.com/Zeracronius/DynamicTradeInterface/blob/master/1.6/Schemas/TradeValidationDef.xsd).

### getIconsCallbackHandler
Colon-based method identifier string for the method called when retrieving icons.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnExtraIconTypes/PawnDrawable.cs#L39)

### searchValueCallbackHandler
Colon-based method identifier string for method to allow this icon to provide additional searchable strings. Optional.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/Columns/ColumnExtraIconTypes/PawnDrawable.cs#L144)