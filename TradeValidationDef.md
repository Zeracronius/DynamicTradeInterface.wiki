TradeValidationDef allows a mod to either block trade, or show a prompt/confirmation popup window.

```xml
	<DynamicTradeInterface.Defs.TradeValidationDef>
		<defName>defname</defName>
		<validationCallbackHandler>My.Namespace:Method</validationCallbackHandler>
	</DynamicTradeInterface.Defs.TradeValidationDef>
```
XSD schema can be found [here](https://github.com/Zeracronius/DynamicTradeInterface/blob/master/1.6/Schemas/TradeValidationDef.xsd).

## Members

### validationCallbackHandler
Colon-based method identifier string for method called to validate a trade deal. Required.

[Example](https://github.com/Zeracronius/DynamicTradeInterface/blob/734c5e44871ad33293a0f2e9c2a2ba0ee87fa656/Source/DynamicTradeInterface/UserInterface/TradeValidation/SellingEltex.cs#L76)