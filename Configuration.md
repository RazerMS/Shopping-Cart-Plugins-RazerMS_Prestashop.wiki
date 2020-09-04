1. Login at Prestashop Back Office as admin and navigate to menu _**`Modules & Services`**_ > _**`Modules & Services`**_.

2. Search _**`Razer Merchant Services`**_. Click on the _**`Configure`**_ button.
![Annotation 2020-03-13 160551](https://user-images.githubusercontent.com/19460508/76601774-9928f080-6544-11ea-9799-1b1daf184894.png)
3. Fill in your _**`Merchant ID`**_ and _**`Verify Key`**_ given by our support teams.
4. Tick a channel name that you subscribe (Only available at Prestashop Version 1.5.6.x and above - Using Seamless Integration). 
![Annotation 2020-03-13 160920](https://user-images.githubusercontent.com/19460508/76601998-05a3ef80-6545-11ea-96d2-290032960084.png)
5. Login to _**`RazerMS Merchant Portal`**_, navigate to _**`Transactions -> Settings`**_ page. Scroll down until you see _**`Callback URL`**_. Fill in the value at textbox as below:
    * Return URL : http://_**`xxxxxxxxxxxxxx`**_/index.php?fc=module&module=molpay&controller=callback_ipn
    * Notification URL : http://_**`xxxxxxxxxxxxxx`**_/index.php?fc=module&module=molpay&controller=callback_ipn
    * Callback URL : http://_**`xxxxxxxxxxxxxx`**_/index.php?fc=module&module=molpay&controller=callback_ipn
    * Set enable Return IPN to YES.
    * Set enable Notification IPN to YES.
    * Set enable Callback IPN to YES.