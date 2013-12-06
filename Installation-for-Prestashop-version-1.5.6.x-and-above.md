## Requirement
Prestashop version 1.5.5.x and above

## Installation instruction
1. Download this plugin for release channel [Version 2.x.x](https://github.com/MOLPay/Prestashop_Plugin/releases/tag/v2.0.1), Extract/Unzip the files.

1. Upload or copy those file and folder into your Prestashop root folder.

1. Please ensure the file permission is correct. It's recommended to CHMOD to 775.
(Skip this if your magento is not hosted not in UNIX environment).

1. Login as Prestashop Store Admin, click to `Modules` > `Modules` menu.

1. Search MOLPay Malaysia Online Payment Gateway. Click the install button if it's not being install yet.

1. After installation is completed, Click on the `Configure` text to open the MOLPay back-end configuration.

1. Fill in the Merchant ID and Merchant Vkey. If you ain't get it. Please contact our support.

1. Save the configuration. Then login to MOLPay merchant system. [MOLPay Merchant Login](https://www.onlinepayment.com.my/MOLPay/)

1. Click on the MERCHANT PROFILE menu. Fill in return URL and Callback URL with your shopping cart URL.
```Return URL : http://xxxxxxxxxxxxxx/index.php?fc=module&module=molpay&controller=validation```  
```Callback URL : ```  
*Replace xxxxxxxxxxxxxx with your shoppingcart domain  
*For Callback URL, we will provide an update later. Sorry for inconvenience. 
    
1. Save the configuration.

## Notes

* Please test with sandbox account first before using a real one
* If you encounter any problem, Submit an issued or mail to our support@molpay.com