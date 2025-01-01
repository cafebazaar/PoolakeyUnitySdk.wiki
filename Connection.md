<br/><br/>
### I. Create payment class in start or awake method where you initialise your monobehaviour class which supposed to handle payment:
In order to work with Poolakey, You need to construct an instance of Payment class:


```c#
private Payment _payment;
```

```c#
SecurityCheck securityCheck = SecurityCheck.Enable("PUBLIC RSA KEY OF YOUR APP");
PaymentConfiguration paymentConfiguration = new PaymentConfiguration(securityCheck);
_payment = new Payment(paymentConfiguration);
```
Your RSA key you can find in your Bazaar panel when you created your app.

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
    // Success
    // Do something ...
    return;
}
//Failiure
// Do something ...
```
<br/>

Using callback :
```c#
_ = _payment.Connect(OnPaymentConnect);

void OnPaymentConnect(Result result)
{
    if (result.status == Status.Success)
    {
        // Success
        // Do something ...
        return;
    }
    //Failiure
    // Do something ...
}
```
<br/>

As you can see one could determine whether or not the initialisation were successfull by checking the status property of result.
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

Check the sample provided with the SDK in case you want more details about how it could be intitialised and disconnected.
***
Third Step: [Get SKU-Details](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/Get-SKU-Details)
