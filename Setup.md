In order to make use of the Jekyll-EWP plugin, you need:
* A PayPal business account
* [A private key, public certificate, and a copy of paypal's public certificate](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#id08A3I0PD04Y)


# Steps
1. Download or clone the repository and copy the `jekyllEWP.rb` file into the `_plugins` folder on your jekyll site
2. [Add your public certificate to your paypal business account](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#id08A3I0Q0CQN). Be sure to download Paypal's Certificate if you havent already and save a copy of your Certificate ID.
![screenshot](https://i.imgur.com/yDXYclx.png)
3. Set up your [Environment Variables](https://github.com/MoralCode/Jekyll-EWP/wiki/Environment-Variables). (You will need your two public certificates and your private key file here)
4. Add the following options to your `_config.yml`:
```
paypal_cert_id: [the certificate ID you saved earlier]
paypal_email_address: [your paypal business email]
paypal_sandbox_mode: [true if you want to test using a [sandbox account](https://developer.paypal.com/docs/classic/lifecycle/ug_sandbox/#the-testing-process), false otherwise]
```
3. Make sure you have `name` and `price` values set in the front matter of the page where these buttons will appear. This is where the tag gets the name and price of your item/donation.
4. [Add the tag to your page](https://github.com/MoralCode/Jekyll-EWP/wiki/Tag-Syntax)
6. [Block unencrypted payments on your paypal account](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#blocking-unprotected-and-non-encrypted-website-payments)