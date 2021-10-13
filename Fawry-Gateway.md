Welcome to the gateways wiki!
# Fawry

![fawry logo](https://fawry.com/wp-content/uploads/2019/02/fawry-245x180.png)

In this article, you will learn how to use Fawry service through this package in a few minutes and very easily

Fawry service is an available Egyptian electronic payment service that can be used in your commercial website. Therefore, I found from my point of view that the paths available from the portal are not easy in terms of writing the provided code, and I had to provide this part in an easy and effortless way

This part is based on the following link. You can view the content of the link and compare it with what is presented in this article to know how to include your paths in an organized manner.
 [developer.fawrystaging](https://developer.fawrystaging.com/docs/server-apis/server-apis-overview)

all available methods 
```
//Phpanonymous\Geteways\Payments\Fawry
// this package using guzzel package should be installed on your project 
	// available payment methods and cancel and refund api
	protected $methods = ['CARD', 'MWALLET', 'PAYATFAWRY', 'VALU', 'CASHONDELIVERY', 'REFUND', 'CANCEL'];
```

### Create Payments Using Card & 3D Secure Authentication Card Payments

[Visit page - Create Payments Using Card ](https://developer.fawrystaging.com/docs/server-apis/create-payment-card-apis)

 ```
gateway('fawry')
	->method('CARD')
	->query([
		'merchantRefNum' => '99900642041',
		'cardNumber' => '4242424242424242',
		'cardExpiryMonth' => '05',
		'cardExpiryYear' => '21',
		'cvv' => '123',
		'customerMobile' => '01234567891',
		'customerEmail' => 'example@gmail.com',
		'customerProfileId' => '777777',
		'amount' => '580.55',
		'currencyCode' => '580.55',
		'currencyCode' => 'EGP',
		//'language' => 'en-gb',// auto setter by app()->getLocale()
		'description' => 'example transaction description',
		'chargeItems' => [
			'itemId' => '897fa8e81be26df25db592e81c31c',
			'description' => 'Item Description',
			'price' => '580.55',
			'quantity' => '1',
			'signature' => '1',
		],
		'returnUrl' => url('payment/callback/fawry'),
	])->purchase();
```

### Authorize and Capture Payments

[visit page - Authorize and Capture Payments](https://developer.fawrystaging.com/docs/server-apis/auth-capture-payment-apis)

```
gateway('fawry')
	->method('CARD')
	->query([
		'merchantRefNum' => '99900642041',
		// if you want use cardtoken remove cardNumber Parameter
		//'cardToken' => 'ac0a1909256e8bb5a35a6311c5e824c223d13ae877c5bb0419350b01c619d59d',
		'cardNumber' => '4242424242424242',
		'cardExpiryMonth' => '05',
		'cardExpiryYear' => '21',
		'cvv' => '123',
		'customerMobile' => '01234567891',
		'customerEmail' => 'example@gmail.com',
		'customerProfileId' => '777777',
		'amount' => '580.55',
		'currencyCode' => '580.55',
		'currencyCode' => 'EGP',
		//'language' => 'en-gb',// auto setter by app()->getLocale()
		'description' => 'example transaction description',
		'chargeItems' => [
			'itemId' => '897fa8e81be26df25db592e81c31c',
			'description' => 'Item Description',
			'price' => '580.55',
			'quantity' => '1',
			'signature' => '1',
		],
		'authCaptureModePayment' => true,
	])->purchase();
```

### E-Wallet Payments
[visit e wallet payments page ](https://developer.fawrystaging.com/docs/server-apis/mobile-wallet-payment)

```
gateway('fawry')
	->method('MWALLET')
	->query([
		'merchantRefNum' => '99900642041',
		'customerMobile' => '01234567891',
		'customerEmail' => 'example@gmail.com',
		'customerProfileId' => '777777',
		'amount' => '580.55',
		'currencyCode' => 'EGP',
		//'language' => 'en-gb',// auto setter by app()->getLocale()
		'description' => 'example transaction description',
		'chargeItems' => [
			'itemId' => '897fa8e81be26df25db592e81c31c',
			'description' => 'Item Description',
			'price' => '580.55',
			'quantity' => '1',
			'signature' => '1',
		],
	])
	->purchase(); // return json file to view QR code in your page {walletQr}

//get payment status
$gateway = gateway('fawry')->query([
	'version' => 2, // 1 , 2
	'merchantRefNum' => '99900642041',
])->status(); // get status payment by merchantRefNum

```


## Create Payment Requests Using FawryPay Reference Number {PAYATFAWRY}
[Create Payment Requests Using FawryPay Reference Number](https://developer.fawrystaging.com/docs/server-apis/create-payment-refno-apis)
```
gateway('fawry')
	->method('PAYATFAWRY')
	->query([
		'merchantRefNum' => '99900642041',
		'customerMobile' => '01234567891',
		'customerEmail' => 'example@gmail.com',
		'customerProfileId' => '777777',
		'amount' => '580.55',
		'currencyCode' => '580.55',
		'currencyCode' => 'EGP',
		//'language' => 'en-gb',// auto setter by app()->getLocale()
		'description' => 'example transaction description',
		'chargeItems' => [
			'itemId' => '897fa8e81be26df25db592e81c31c',
			'description' => 'Item Description',
			'price' => '580.55',
			'quantity' => '1',
			'signature' => '1',
		],
		'returnUrl' => url('payment/callback/fawry'),
	])
	->purchase();
```

### Create Payments with Bank Installments

[Create Payments with Bank Installments](https://developer.fawrystaging.com/docs/server-apis/create-payment-bank-apis)

```

gateway('fawry')
	->method('CARD')
	->getInstallment(['accountNumber' => 'is0N%2BYQzlE4%3D']);

```

### Create Payments using ValU Installments

[Create Payments using ValU Installments](https://developer.fawrystaging.com/docs/server-apis/create-payment-valu-apis)

```
gateway('fawry')
	->method('VALU')
	->query([
		'merchantRefNum' => '99900642041',
		'customerMobile' => '01234567891',
		'customerEmail' => 'example@gmail.com',
		'customerProfileId' => '777777',
		'amount' => '580.55',
		'currencyCode' => 'EGP',
		//'language' => 'en-gb',// auto setter by app()->getLocale()
		'description' => 'example transaction description',
		'chargeItems' => [
			'itemId' => '897fa8e81be26df25db592e81c31c',
			'description' => 'Item Description',
			'price' => '580.55',
			'quantity' => '1',
			'signature' => '1',
		],
		'valuCustomerCode' => '123455',
	])
	->purchase();
```

### Refund API
[Refund API](https://developer.fawrystaging.com/docs/server-apis/refund-issue-api)
```
gateway('fawry')
	->method('REFUND')
	->query([
		'referenceNumber' => '99900642041',
		'refundAmount' => '01234567891',
		//'reason' => 'test reason',
	])->refund();
```

### Cancel Unpaid Order API

[Cancel Unpaid Order API](https://developer.fawrystaging.com/docs/server-apis/cancel-payment-api)

```
gateway('fawry')
	->method('CANCEL')
	->query([
		'orderRefNo' => '99900642041',
		'merchantAccount' => '12345678',
		'lang' => 'ar-eg',
	])->unPaid();
```

### get payment status
[v1 ](https://developer.fawrystaging.com/docs/server-apis/payment-notifications/get-payment-status)
[v2](https://developer.fawrystaging.com/docs/server-apis/payment-notifications/get-payment-status-v2)
```
$gateway = gateway('fawry')->query([
	'version' => 2, // 1 , 2
	'merchantRefNum' => '99900642041',
])->status(); // get status payment by merchantRefNum
```

