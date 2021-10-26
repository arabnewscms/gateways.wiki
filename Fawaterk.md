# Fawaterk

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

1 - Create Invoice OR SendPayment
2 - Get payment methods (Step 1)
3 - Execute Payment (Step 2)


