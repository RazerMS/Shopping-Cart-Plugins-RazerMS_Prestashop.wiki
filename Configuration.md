1. Login at Prestashop Back Office as admin and navigate to menu _**`Modules & Services`**_ > _**`Modules & Services`**_.

2. Search _**`MOLPay`**_. Click on the _**`Configure`**_ button.
[[images/Prestashop-1.6.x-Admin-Module-List-Preview-v2.2.1.png]]
3. Fill in your _**`Merchant ID`**_ and _**`Verify Key`**_ given by our support teams.
4. Tick a channel name that you subscribe (Only available at Prestashop Version 1.5.6.x and above - Using Seamless Integration). 
[[images/Prestashop-1.6.x-Admin-Configuration-Page-Preview-v2.2.1.png]]
5. Login to MOLPay Merchant Admin, navigate to Merchant Profile page. Scroll down until you see Callback URL. Fill in the value at textbox as below:
** Callback URL : http://xxxxxxxxxxxxxx/index.php?fc=module&module=molpay&controller=callback_ipn
** Set enable Callback IPN to YES.