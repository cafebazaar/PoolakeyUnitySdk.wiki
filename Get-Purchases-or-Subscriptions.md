## Get Player Purchases :
<br/>

You can query player's purchased products by using `GetOwnedProducts` function in Payment class:

`type` -> Select product type. default value is `Payment.Type.inApp`.  

Using async :
```c#
var result = await payment.GetOwnedProducts();
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    foreach (var purchase in result.data)
    {
        Debug.Log(purchase.ToString());
    }
}
```

Using callback :

```c#
_ = payment.GetOwnedProducts(Payment.Type.inApp, OnReceiveOwnedProducts);
void OnReceiveOwnedProducts(OwnedProductsResult result)
{
    Debug.Log($"{result.message}, {result.stackTrace}");
    if (result.status == Status.Success)
    {
        foreach (var purchase in result.data)
        {
            Debug.Log(purchase.ToString());
        }
    }
}
```
<br/>

***
<br/>

## Get Player Subscriptions :
<br/>

You can query player's subscribed products by using `GetOwnedProducts` function in Payment class:

`type` -> Select product type. You have to set `Payment.Type.subscription` for get player subscription items.  

Using async :
```c#
var result = await payment.GetOwnedProducts(Payment.Type.subscription);
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    foreach (var purchase in result.data)
    {
        Debug.Log(purchase.ToString());
    }
}
```

Using callback :

```c#
_ = payment.GetOwnedProducts(Payment.Type.subscription, OnReceiveOwnedProducts);
void OnReceiveOwnedProducts(OwnedProductsResult result)
{
    Debug.Log($"{result.message}, {result.stackTrace}");
    if (result.status == Status.Success)
    {
        foreach (var purchase in result.data)
        {
            Debug.Log(purchase.ToString());
        }
    }
}
```
<br/><br/><br/>

***
Fifth Step: [Purchase or Subscribe](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/Purchase-or-Subscribe)
