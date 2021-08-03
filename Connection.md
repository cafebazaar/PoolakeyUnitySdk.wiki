<br/><br/>
### I. Create payment class in start method :
In order to work with Poolakey, You need to construct an instance of Payment class:


```c#
private Payment payment;
```

```c#
SecurityCheck securityCheck = SecurityCheck.Enable("PUBLIC RSA KEY OF YOUR APP");
PaymentConfiguration paymentConfiguration = new PaymentConfiguration(securityCheck);
payment = new Payment(paymentConfiguration);
```

You can also disable local security checks, only if you're using [Bazaar's REST API](http://developers.cafebazaar.ir/en/docs/developer-api-v2-introduction/developer-api-v2-getting-started/) by passing SecurityCheck.Disable object in PaymentConfiguration class.
```c#
SecurityCheck securityCheck = SecurityCheck.Disable();
```
<br/>

***
<br/>

### II. Connect payment class :
You need to connect to the in-app billing service via connect function in Payment class.

Poolaky unity SDK provides two method types for all API implementations :
1. Async
2. Callback
<br/><br/>


Using async :
```c#
var result = await payment.Connect();
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    // Do something ...
}
```
<br/>

Using callback :
```c#
_ = payment.Connect(OnPaymentConnect);

void OnPaymentConnect(Result result)
{
    if (result.status == Status.Success)
    {
        // Do something ...
    }
}
```
<br/>

***
<br/>

### III. Disconnect payment on application quit :
You have to disconnect from the Poolakey when your game gets destroyed.
```c#
void OnApplicationQuit()
{
    payment.Disconnect();
}
```
<br/><br/><br/>

***
Third Step: [Get SKU-Details](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/Get-SKU-Details)
