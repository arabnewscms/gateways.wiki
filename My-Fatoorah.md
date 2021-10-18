# My Fatoorah 

[![](https://xm.eber.co/img/v2/experiences/myfatoorah.png)](https://myfatoorah.com)

## Overview
It is definitely a safe, good, and easy-to-use payment gateway that does not need a lot of settings

Therefore, I did not hesitate even for a moment in preparing and facilitating its tools in a better way and also faster without the need to write more codes inside this package

Login to your Account to get `secret_key & token` from dashboard : https://demo.myfatoorah.com/En/All/Account/LogIn
Let me explain a few things to you

After installing the package  you need to prepare `config/gateways.php` file

to add your configuration from demo account before going to live

```
'myfatoorah' => [
			"mode" => "sandbox", // sandbox OR demo , live
			"secret_key" => "",
			"token" => "",
		],
```

And now let's dwell on the use of the package according to the values ​​in the official documents of the portal

from this link : https://myfatoorah.readme.io/docs/overview

We will start by reviewing the examples in turn, taking into consideration all the values contained in each link for each part that can be used in the portal.

In this document, we will talk about the following

1. Invoice 
2. Gateway Integration
3. Direct Payment
4. Tokenization
5. Recurring Payment
6. Payment Inquiry
7. Refund
8. Shipping
9. Supplier

With this we have covered everything permissible in the service so far

### 1. Invoice 
  
Here we will learn how to create an invoice according to the data of this link
Without any other additions, we are committed here to everything that came from the portal with very simple lines

visit this code sample link : https://myfatoorah.readme.io/docs/invoice-link-sample-code
```
//Fill customer address array
/* $customerAddress = array(
'Block'               => 'Blk #', //optional
'Street'              => 'Str', //optional
'HouseBuildingNo'     => 'Bldng #', //optional
'Address'             => 'Addr', //optional
'AddressInstructions' => 'More Address Instructions', //optional
); */

//Fill invoice item array
/* $invoiceItems[] = [
'ItemName'  => 'Item Name', //ISBAN, or SKU
'Quantity'  => '2', //Item's quantity
'UnitPrice' => '25', //Price per item
]; */

// Create an invoice https://myfatoorah.readme.io/docs/invoice-link-sample-code
return gateway('myfatoorah')
	->method('INVOICE')
	->query([
		'NotificationOption' => 'ALL', // EML , SMS , LNK and ALL
		'InvoiceValue' => '50',
		'CustomerName' => 'Mahmoud Ibrahim',
		'CustomerEmail' => 'email@example.com',
		'MobileCountryCode' => '+20',
		'CustomerMobile' => '0123456789',
		//'CallBackUrl'        => 'https://example.com/callback.php',
		//'ErrorUrl'           => 'https://example.com/callback.php', //or 'https://example.com/error.php'
		//'DisplayCurrencyIso' => 'KWD',
		//'Language'           => 'en', //or 'ar'
		//'CustomerReference'  => 'orderId',
		//'CustomerCivilId'    => 'CivilId',
		//'UserDefinedField'   => 'This could be string, number, or array',
		//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
		//'SourceInfo'         => 'Laravel', //For example: (Laravel/Yii API Ver2.0 integration)
		//'CustomerAddress'    => $customerAddress,
		//'InvoiceItems'       => $invoiceItems,
	])
	//->redirect() // auto redirect to invoice LINK {you can remove this method}
	->create();
```
**attention** you have to see this feature method (->redirect()) 

Once you use this function, you will be able to transfer the user to the portal to complete the payment of the bill directly, and in the event of not using it, the data for the process will be returned to you
Such as the invoice link and the status of the process and so on...

### 2. Gateway Integration
#### initiate payment
 
This is the special method according to the following link : https://myfatoorah.readme.io/docs/initiate-payment
```
//  Gateway Integration  https://myfatoorah.readme.io/docs/gateway-integration-sample-code
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php'
	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Laravel', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,
];
// InitiatePayment https://myfatoorah.readme.io/docs/initiate-payment
// return @array PaymentMethods
return gateway('myfatoorah')->query($data)->init();
```
#### Execute Payment

According to the parameters in the following link : https://myfatoorah.readme.io/docs/execute-payment

```
return gateway('myfatoorah')
	->query($data)
	//->redirect() // auto redirect to process LINK {you can remove this method}
	->exec(6); // 6 LIKE MADA Method ID  
```

**attention** you have to see this feature method (->redirect()) 

Once you use this function, you will be able to transfer the user to the portal to complete the payment of the bill directly, and in the event of not using it, the data for the process will be returned to you
Such as the invoice link and the status of the process and so on...



### 3. Direct Payment

To Make Direct Payment 

According to the parameters given in the following link : https://myfatoorah.readme.io/docs/direct-payment-sample-code
```
// DirectPayment https://myfatoorah.readme.io/docs/direct-payment-sample-code
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php'
	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Pure PHP', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,
];

// return @array or auto redirect
return gateway('myfatoorah')
	->query($data)
	->card([
		'PaymentType' => 'card',
		'Bypass3DS' => false,
		'Card' => [
			'Number' => '5123450000000008',
			'ExpiryMonth' => '05',
			'ExpiryYear' => '21',
			'SecurityCode' => '100',
			'CardHolderName' => 'fname lname',
		],
	])
	//->redirect() // auto redirect to proccess LINK {you can remove this method}
	->exec(20); /* 20 LIKE Visa/Master Direct OR 9 LIKE Visa/Master Direct 3DS Flow Method ID from PaymentMethodsId */
```

**attention** you have to see this feature method (->redirect()) 

Once you use this function, you will be able to transfer the user to the portal to complete the payment of the bill directly, and in the event of not using it, the data for the process will be returned to you
Such as the invoice link and the status of the process and so on...



### 4. Tokenization

#### Tokenization 
(Save the payment card using a token) 

https://myfatoorah.readme.io/docs/tokenization-sample-code

```
// Tokenization (Save the payment card using a token) https://myfatoorah.readme.io/docs/tokenization-sample-code
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php'
	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Pure PHP', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,
];

// return @array or auto redirect
if (session()->has('myfatoorah_token_id')) {
	$card = [
		'PaymentType' => 'token',
		'token' => session('myfatoorah_token_id'),
		'Card' => [
			'SecurityCode' => '100',
		],
	];
} else {
	$card = [
		'PaymentType' => 'card',
		'Bypass3DS' => true,
		'SaveToken' => true,
		'Card' => [
			'Number' => '5123450000000008',
			'ExpiryMonth' => '05',
			'ExpiryYear' => '21',
			'SecurityCode' => '100',
			'CardHolderName' => 'fname lname',
		],
	];
}
return gateway('myfatoorah')
	->query($data)
	->card($card)
	//->redirect() // auto redirect to payment LINK {you can remove this method}
	->exec(20); /* 20 LIKE Visa/Master Direct OR 9 LIKE Visa/Master Direct 3DS Flow Method ID from PaymentMethodsId */
// attention : maybe save token not working with your server message (Save token is not enabled for your account) - you should be contact administrator to enable this feature
```

**attention** you have to see this feature method (->redirect()) 

Once you use this function, you will be able to transfer the user to the portal to complete the payment of the bill directly, and in the event of not using it, the data for the process will be returned to you
Such as the invoice link and the status of the process and so on...

#### CancelToken 
 https://myfatoorah.readme.io/docs/canceltoken

```
// CancelToken https://myfatoorah.readme.io/docs/canceltoken
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php'
	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Laravel', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,
];

// return @array
return gateway('myfatoorah')
	->method('CANCELTOKEN')
	->query([
		'token' => 'TOKEN2439',
	])
	->cancelToken();
```




### 5. Recurring Payment

Recurring Payment https://myfatoorah.readme.io/docs/recurring-payment

#### Execute Payments automatically
```
// Recurring Payment https://myfatoorah.readme.io/docs/recurring-payment
// Execute Payments automatically
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php',
	'RecurringModel' => [
		'RecurringType' => 'Custom', // Custom , Daily , Weekly and Monthly
		'IntervalDays' => 180, // if RecurringType = Custom value between (1-180 days)
		'Iteration' => 1,
	],
	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Pure PHP', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,
];

// return @array
// RecurringModel maybe not enabled for your account contact administration to enable it
return gateway('myfatoorah')
	->method('RECURRING')
	->query($data)
	//->redirect() // auto redirect to payment LINK {you can remove this method}
	->exec(6); /* 6 LIKE MADA Method ID or other PaymentMethodsId*/


// GetRecurringPayment https://myfatoorah.readme.io/docs/getrecurringpayment
// return @array
// RecurringModel maybe not enabled for your account contact administration to enable it
return gateway('myfatoorah')->getRecurringList();

```
### 6. Payment Inquiry

#### GetPaymentStatus 
https://myfatoorah.readme.io/docs/get-payment-status

```
// GetPaymentStatus https://myfatoorah.readme.io/docs/get-payment-status
// return @array
return gateway('myfatoorah')
	->status([
		'Key' => '123456789',
		'KeyType' => 'PaymentId', // "InvoiceId" or "PaymentId"
	]);
```

### 7. Refund

#### MakeRefund 
https://myfatoorah.readme.io/docs/get-payment-status

```
// return @array
return gateway('myfatoorah')
	->refund([
		'Key' => '123456789',
		'KeyType' => 'PaymentId', // "InvoiceId" or "PaymentId"
		"Amount" => 40, // should counvert amount to portal currency ( can be full / partial refund)
		"Comment" => "Test Refund",
		"RefundChargeOnCustomer" => false,
		"ServiceChargeOnCustomer" => false,
		//Fill optional Data
		//"AmountDeductedFromSupplier"=> 0
	]);
```



### 8. Shipping
#### Create Shipping Invoice  
 https://myfatoorah.readme.io/docs/shipping

```
// GetCountries https://myfatoorah.readme.io/docs/get-countries
// return @array | fetch all countries
return gateway('myfatoorah')->getCountries(); // fetch all countries

// return @array | find by country name and get country code
return gateway('myfatoorah')->getCountries('EGYPT')['CountryCode']; //EG

// GetCities https://myfatoorah.readme.io/docs/get-cities

// return @array | find by country name and get country code
$countryCode = gateway('myfatoorah')->getCountries('EGYPT')['CountryCode']; //EG

return gateway('myfatoorah')->getCities([
	'shippingMethod' => 2, // 1 for DHL | 2 for ARAMEX
	'countryCode' => $countryCode,
	//'searchValue' => '', // The search key that will filter the cities by names
]);

// Calculate Shipping Charge https://myfatoorah.readme.io/docs/shipping-sample-code
return gateway('myfatoorah')->calculate([
	'shippingMethod' => 2, // 1 for DHL | 2 for ARAMEX
	'Items' => [
		[
			'ProductName' => 'Product Name (In English)', //ISBAN, or SKU
			'Description' => 'Description (In English)',
			'Quantity' => 2, //Item's quantity
			'UnitPrice' => 25, //Price per item
			'Weight' => 0.250, //Weight must be in kg.
			'Width' => 11.4, //It must be in cm.
			'Height' => 2.6, //It must be in cm.
			'Depth' => 3.2, //It must be in cm.
		],
	],
	'CityName' => 'DUBAI',
	'PostalCode' => '12345',
	'CountryCode' => 'AE',
]);
```

#### Create Invoice Link with Shipping 
 https://myfatoorah.readme.io/docs/shipping-sample-code

```
return gateway('myfatoorah')
	->method('INVOICE_SHIPPING')
	->query([
		'NotificationOption' => 'ALL', // EML , SMS , LNK and ALL
		'InvoiceValue' => '50',
		'CustomerName' => 'Mahmoud Ibrahim',
		'CustomerEmail' => 'email@example.com',
		'MobileCountryCode' => '+20',
		'CustomerMobile' => '0123456789',

		// Shipping area Start//
		'InvoiceItems' => $invoiceItems,
		'ShippingConsignee' => $ShippingConsignee,
		'ShippingMethod' => 2, // 1 for DHL | 2 for ARAMEX
		// Shipping area End//

		//'CallBackUrl'        => 'https://example.com/callback.php',
		//'ErrorUrl'           => 'https://example.com/callback.php', //or 'https://example.com/error.php'
		//'DisplayCurrencyIso' => 'KWD',
		//'Language'           => 'en', //or 'ar'
		//'CustomerReference'  => 'orderId',
		//'CustomerCivilId'    => 'CivilId',
		//'UserDefinedField'   => 'This could be string, number, or array',
		//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
		//'SourceInfo'         => 'Pure PHP', //For example: (Laravel/Yii API Ver2.0 integration)
		//'CustomerAddress'    => $customerAddress,
		//'InvoiceItems'       => $invoiceItems,
	])
	//->redirect() // auto redirect to invoice LINK {you can remove this method}
	->create();
```
#### Gateway Integration with Shipping 
(InitiatePayment with Shipping)
https://myfatoorah.readme.io/docs/shipping-sample-code
```
//Gateway Integration with Shipping
// (InitiatePayment with Shipping)
//Fill invoice item array
$invoiceItems[] = [
	'ItemName' => 'Item Name', //ISBAN, or SKU
	'Quantity' => '2', //Item's quantity
	'UnitPrice' => '25', //Price per item
	'weight' => 0.250, //Weight must be in kg.
	'Width' => 11.4, //It must be in cm.
	'Height' => 2.6, //It must be in cm.
	'Depth' => 3.2, //It must be in cm.
];

//Shipping Consignee
$ShippingConsignee = [
	//Fill required data
	'PersonName' => 'fname lname',
	'Mobile' => '1234567890',
	'LineAddress' => 'Address',
	'CityName' => 'DUBAI',
	'PostalCode' => '12345',
	'CountryCode' => 'AE',
	//Fill optional data
	//'EmailAddress' => 'email@example.com',
];

//  Gateway Integration with Shipping
//  https://myfatoorah.readme.io/docs/shipping-sample-code
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php',

	// Shipping area Start//
	'InvoiceItems' => $invoiceItems,
	'ShippingConsignee' => $ShippingConsignee,
	'ShippingMethod' => 2, // 1 for DHL | 2 for ARAMEX
	// Shipping area End//

	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Pure PHP', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,
];
// return @array PaymentMethods
return gateway('myfatoorah')->query($data)->init();

// OR you can Execute with same values
//  Gateway Integration ExecutePayment with Shipping https://myfatoorah.readme.io/docs/execute-payment
// return @array
return gateway('myfatoorah')
	->query($data)
	//->redirect() // auto redirect to proccess LINK {you can remove this method}
	->exec(6); /* 6 LIKE MADA Method ID PaymentMethodId*/

// OR Direct Payment with Shipping
//  Gateway Integration with Shipping (Direct Payment with Shipping)
//  https://myfatoorah.readme.io/docs/shipping-sample-code
$data = [
	'CurrencyIso' => 'KWD',
	'InvoiceAmount' => '100',
	'InvoiceValue' => '50',
	'CallBackUrl' => 'https://example.com/callback.php',
	'ErrorUrl' => 'https://example.com/callback.php', //or 'https://example.com/error.php'
	// Shipping area Start//
	'InvoiceItems' => $invoiceItems,
	'ShippingConsignee' => $ShippingConsignee,
	'ShippingMethod' => 2, // 1 for DHL | 2 for ARAMEX
	// Shipping area End//
	//Fill optional data
	//'CustomerName'       => 'fname lname',
	//'DisplayCurrencyIso' => 'KWD',
	//'MobileCountryCode'  => '+965',
	//'CustomerMobile'     => '1234567890',
	//'CustomerEmail'      => 'email@example.com',
	//'Language'           => 'en', //or 'ar'
	//'CustomerReference'  => 'orderId',
	//'CustomerCivilId'    => 'CivilId',
	//'UserDefinedField'   => 'This could be string, number, or array',
	//'ExpiryDate'         => '', //The Invoice expires after 3 days by default. Use 'Y-m-d\TH:i:s' format in the 'Asia/Kuwait' time zone.
	//'SourceInfo'         => 'Pure PHP', //For example: (Laravel/Yii API Ver2.0 integration)
	//'CustomerAddress'    => $customerAddress,
	//'InvoiceItems'       => $invoiceItems,

];
// return @array or auto redirect
return gateway('myfatoorah')
	->query($data)
	->card([
		'PaymentType' => 'card',
		'Bypass3DS' => false,
		'Card' => [
			'Number' => '5123450000000008',
			'ExpiryMonth' => '05',
			'ExpiryYear' => '21',
			'SecurityCode' => '100',
			'CardHolderName' => 'fname lname',
		],
	])
	//->redirect() // auto redirect to proccess LINK {you can remove this method}
	->exec(20); /* 20 LIKE Visa/Master Direct OR 9 LIKE Visa/Master Direct 3DS Flow Method ID from PaymentMethodsId */
```

### 9. Supplier

#### CreateSupplier 
https://myfatoorah.readme.io/docs/create-supplier
```
//CreateSupplier https://myfatoorah.readme.io/docs/create-supplier
return gateway('myfatoorah')->createSupplier([
	'SupplierName' => 'name',
	'Mobile' => '123456789',
	'Email' => 'a@b.com',
	'CommissionValue' => 0,
	'CommissionPercentage' => 0,
	'DepositTerms' => 'Daily',
	'BankId' => 1,
	'BankAccountHolderName' => '',
	'BankAccount' => '',
	'Iban' => '',
	'IsActive' => true,
]);
```
#### Edit Supplier 
https://myfatoorah.readme.io/docs/edit-supplier

```
//Edit Supplier https://myfatoorah.readme.io/docs/edit-supplier

return gateway('myfatoorah')->editSupplier([
	'SupplierCode' => 5, // LIKE supplie id
	'SupplierName' => 'Mahmoud Mohamed',
	'Mobile' => '123456789',
	'Email' => 'php.anonymous1@gmail.com',
	'CommissionValue' => 0,
	'CommissionPercentage' => 0,
	'DepositTerms' => 'Daily', // Daily,Weekly,Monthly and OnDemand
	'BankId' => 1,
	'BankAccountHolderName' => '',
	'BankAccount' => '',
	'Iban' => '',
	'IsActive' => true,
]);
```
#### GET ALL Supplier 
https://myfatoorah.readme.io/docs/get-suppliers

```
//GET ALL Supplier https://myfatoorah.readme.io/docs/get-suppliers
return gateway('myfatoorah')->GetSuppliers();

```

#### GetSupplierDeposits 
https://myfatoorah.readme.io/docs/get-supplier-deposits
```
//GetSupplierDeposits https://myfatoorah.readme.io/docs/get-supplier-deposits
return gateway('myfatoorah')->GetSupplierDeposits([
	'SupplierCode' => 5,
	// 'search' => '',
	// 'start' => '',
	// 'length' => '',
	// 'sortColumn' => '',
	// 'sortDirection' => '',
]);
```
#### GetSupplierDocuments 
https://myfatoorah.readme.io/docs/get-supplier-documents

```

//GetSupplierDocuments https://myfatoorah.readme.io/docs/get-supplier-documents

return gateway('myfatoorah')->GetSupplierDocuments([
	'SupplierCode' => 5,
]);
```

#### GetSupplierDashboard 
https://myfatoorah.readme.io/docs/get-supplier-dashboard

```
//GetSupplierDashboard https://myfatoorah.readme.io/docs/get-supplier-dashboard
return gateway('myfatoorah')->GetSupplierDashboard([
	'SupplierCode' => 5,
]);
```
#### UploadSupplierDocument 
https://myfatoorah.readme.io/docs/upload-supplier-document
```
Route::get('upload/file', function () {
	return '
<form method="post" action="' . url('upload/myfatoorah') . '" enctype="multipart/form-data">
<input type="file" name="input_file_name" />
<input type="submit" value="upload" />
' . csrf_field() . '
</form>
 ';
});
Route::post('upload/myfatoorah', function () {

//UploadSupplierDocument https://myfatoorah.readme.io/docs/upload-supplier-document
	return gateway('myfatoorah')->UploadSupplierDocument([
		'SupplierCode' => 5,
		'FileUpload' => 'input_file_name',
		'FileType' => 7, //1,2,3,4,5,6,7
		/*
	1 for Commercial License
	2 for Signature Authorization
	3 for Articles of Association
	4 for Civil Id
	5 for Civil Id Back
	6 for 3-parties contract/ agreement
	7 for Others
*/
		'ExpireDate' => date('Y-m-d h:i:s'),
	]);

});
```

#### MakeSupplierRefund 
https://myfatoorah.readme.io/docs/make-supplier-refund#refundsupplier
```
//MakeSupplierRefund
//https://myfatoorah.readme.io/docs/make-supplier-refund#refundsupplier
return gateway('myfatoorah')->MakeSupplierRefund([
	'Key' => '457990',
	'KeyType' => 'PaymentId', // State either it's "InvoiceId" or "PaymentId",
	'comment' => 'test',
	'RefundChargeOnCustomer' => true,
	'ServiceChargeOnCustomer' => true,
	'VendorDeductAmount' => 50,
	'Suppliers' => [
		'SupplierCode' => 5,
		'SupplierDeductedAmount' => 62,
	],
]);
```
