<br/><br/>
Reterive in-app billing item details such id, title and price :

Using async :
```c#
var result = await payment.GetSkuDetails("PRODUCT_ID");
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    foreach (var sku in result.data)
    {
        Debug.Log(sku.ToString());
    }
}
```

Using callback :

```c#
_ = payment.GetSkuDetails("PRODUCT_ID", OnReceiveSkuDetails);
void OnReceiveSkuDetails(SKUDetailsResult result)
{
    Debug.Log($"{result.message}, {result.stackTrace}");
    if (result.status == Status.Success)
    {
        foreach (var sku in result.data)
        {
            Debug.Log(sku.ToString());
        }
    }
}
```
<br/>

***
<br/>
Reterive subscription item details using callback :

```c#
_ = payment.GetSkuDetails("PRODUCT_ID", OnReceiveSkuDetails, Payment.Type.subscription);
void OnReceiveSkuDetails(SKUDetailsResult result)
{
    Debug.Log($"{result.message}, {result.stackTrace}");
    if (result.status == Status.Success)
    {
        var purchase = result.data;
        Debug.Log(purchase.ToString());
    }
}
```
<br/><br/><br/>

***
Fourth Step: [Get Purchases or Subscriptions](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/Get-Purchases-or-Subscriptions)
