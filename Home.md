Welcome to the PayPal wiki!

**Simple Server Side Integration Using omnipay**

To install Omnipay using composer run the below command

`composer require league/omnipay:^3 omnipay/paypal`

Then run the migrate command

`php artisan migrate`

Then run the seed command

`php artisan db:seed --class=OrderSeeder`

All Done. Now you are good to go. Search as follows

`YourDomainName_/paypal/_any integer in between 1-140`
