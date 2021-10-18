# My Fatoorah 

[![](https://xm.eber.co/img/v2/experiences/myfatoorah.png)](https://myfatoorah.com)

## Overview
It is definitely a safe, good, and easy-to-use payment gateway that does not need a lot of settings

Therefore, I did not hesitate even for a moment in preparing and facilitating its tools in a better way and also faster without the need to write more codes inside this package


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
7. Shipping
8. Supplier

With this we have covered everything permissible in the service so far

### 1. Invoice 

