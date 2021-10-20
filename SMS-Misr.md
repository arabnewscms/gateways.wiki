### SMSMISR gateway

in this page
  As mentioned in this link https://smsmisr.com/Api_SMSMisr.pdf

After installing the package, you must prepare a file `config/gateways.php`

you must add your configuration from your smsmir panel 

```
/**
	 * SMS Providers and Configurations multi providers
	 * default smsmisr
	 */
	'sms' => [
		'smsmisr' => [
			'username' => '',
			'password' => '',
			'sender' => '', // default sender name
			'language' => 1, // 1 For English , 2 For Arabic , 3 For Unicode
		],
	],
```

