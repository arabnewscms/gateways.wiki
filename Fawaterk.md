# Fawaterk


[![https://fawaterk.com/](https://fawaterk.com/wp-content/uploads/2021/02/Fawaterk-Logo-1_en.png)](https://fawaterk.com/)



in this page we are explain how to use Fawaterk gateway payment https://fawaterak-api.readme.io/reference/overview


after download this package and published  config file you may need set your configuration in `config/gateways.php`

to get your api key please register an a business account and follow steps from this link 
https://fawaterak-api.readme.io/reference/getting-started-with-your-api




if you are using the sandbox mode. , you have to know this package auto set this link https://fawaterkstage.com/api/v2 to test your api
if you are use live mode should be use this link https://fawaterk.com/api/v2  
But don't worry, all the links are ready inside


## configuration 
set your api key & mode sandbox or live in section payment 

```
'fawaterk' => [
		 'mode' => 'sandbox', // sandbox , live
		 'api_key' => '',
	      ],
```


We will follow up with quick details all the following steps

1. Create Invoice OR SendPayment

2. Get payment methods (Step 1)

3. Execute Payment (Step 2)

4. Get Payment Or Invoice Data by Invoice_id



## 1. Create Invoice

The method of creating an invoice can be used in this way


Refer to the following link for the values you should use, knowing that the default values are the same as those shown in the current code

https://fawaterak-api.readme.io/reference/sendpayment

```
// Create Invoice OR SendPayment
//https://fawaterak-api.readme.io/reference/sendpayment
return gateway('fawaterak')
	->method('INVOICE')
	->query([
		'cartTotal' => 50,
		'currency' => 'EGP',
		'customer' => [
			"first_name" => "php",
			"last_name" => "anonymous",
			"email" => "php.anonymous1@gmail.com",
			"phone" => "0123456789",
			"address" => "test address",
		],
		'cartItems' => [
			[
				"name" => "this is test order title",
				"price" => "25",
				"quantity" => "1",
			],
			[
				"name" => "this is test order title",
				"price" => "25",
				"quantity" => "1",
			],
		],
	])
	//	->redirect() //  to auto redirect to invoice url you can remove it
	->create();

```

->redirect() This function can take you directly to the payment link

It can be deleted if you want to use the link on an internal page in your application

## 2. Get payment methods (Step 1)

```
// Get payment methods (Step 1)
//https://fawaterak-api.readme.io/reference/initiatepayment
return gateway('fawaterak')->method('METHODS')->all();
 
```


## 3. Execute Payment (Step 2)

Refer to the following link for the values you should use, knowing that the default values are the same as those shown in the current code

https://fawaterak-api.readme.io/reference/inetail-payment-1

```

// Execute Payment (Step 2)
//https://fawaterak-api.readme.io/reference/inetail-payment-1
return gateway('fawaterak')
	->method('PAY')
	->query([
		'payment_method_id' => 2, //2 , 3 etc ...
		'cartTotal' => 50,
		'currency' => 'EGP',
		'customer' => [
			"first_name" => "php",
			"last_name" => "anonymous",
			"email" => "php.anonymous1@gmail.com",
			"phone" => "012345678910",
			"address" => "test address",
		],
		'cartItems' => [
			[
				"name" => "this is test order title",
				"price" => "25",
				"quantity" => "1",
			],
			[
				"name" => "this is test order title",
				"price" => "25",
				"quantity" => "1",
			],
		],
	])
	//	->redirect() //  to auto redirect to invoice url you can remove it
	->create();
```

according to Get Transaction Data
https://fawaterak-api.readme.io/reference/get-transaction-data

you can query and get the invoice details to check if paid,unpaid or other status 

```
// you can use request('invoice_id') or put your invoice id 
gateway('fawaterak')->method('getInvoiceData')->id(123456);
```

That's it

