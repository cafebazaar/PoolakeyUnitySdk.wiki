<br/><br/>
## I. Purchase a product:<br/>
`productId` -> This is the product id that you have defined inside of the developer's panel.  
`type` -> Call `Subscribe` method with `Payment.Type.subscription` enum. default value is `Payment.Type.inApp`.  
`onStart` -> Called while purchase-flowith w have been started.  
`onComplete` -> Called when purchase-flow was acomplished.  
`payload` -> This can be an empty string or anything else that you wish, but it's a good practice to actually pass in some data to help you to verify the purchase.  
`dynamicPriceToken` -> This is a token that the developer can apply to any player to change the price of the product, for more info about this please read the site documentation

Okay, so now you can easily call `Purchase` function in `Payment` class.

Using async :
```c#
var result = await payment.Purchase("PRODUCT_ID");
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    var purchase = result.data;
    Debug.Log(purchase.ToString());
}
```
Using start and complete callbacks with payload data :

```c#
_ = payment.Purchase("PRODUCT_ID", Payment.Type.inApp, OnPuschaseStart, OnPuschaseComplete, "PAYLOAD");

```
<br/>

***
<br/>

## II. Subscribe a product:<br/>
For subscribe absolutely sush purchase method, justyou have set `type` to `Payment.Type.subscription` enum.
<br/>
Using async :

```c#
var result = await payment.Purchase("PRODUCT_ID", Payment.Type.subscription);
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    var purchase = result.data;
    Debug.Log(purchase.ToString());
}
```

Using start and complete callbacks with payload data :
```c#
_ = payment.Purchase("PRODUCT_ID", Payment.Type.subscription, OnSubscribeStart, OnSubscribeComplete, "PAYLOAD");
```
<br/><br/><br/>

***
Last Step: [Consumption](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/Consumption)