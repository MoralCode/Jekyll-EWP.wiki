In order to make use of the Jekyll-EWP plugin, you need:
* A PayPal business account
* [A private key, public certificate, and a copy of paypal's public certificate](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#id08A3I0PD04Y)


# Steps
1. Download or clone the repository and copy the `jekyllEWP.rb` file into the `_plugins` folder on your jekyll site
2. [Add your public certificate to your paypal business account](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#id08A3I0Q0CQN). Be sure to download Paypal's Certificate if you havent already and save a copy of your Certificate ID.
![screenshot](https://i.imgur.com/yDXYclx.png)
3. You will need to paste the contents from _all three_ of these files into the following environment variables 

****

3. Make sure you have `name` and `price` values set in the frontmatter of the page where these buttons will appear
4. Add the tag to your page (see below)
5. [Configure  Environment Variables]()
6. Add the following options to your `_config.yml`:
```
paypal_cert_id:
paypal_email_address:
paypal_sandbox_mode:
```
6. [Block unprotected payments](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#blocking-unprotected-and-non-encrypted-website-payments)