In order to make use of the Jekyll-EWP plugin, you need:
* A PayPal business account
* [A private key, public certificate, and a copy of paypal's public certificate](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#id08A3I0PD04Y)


# Steps
1. Download or clone the repository and copy the `jekyllEWP.rb` file into the `_plugins` folder on your jekyll site
2. [Add your public certificate to your paypal business account](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#id08A3I0Q0CQN). Be sure to download Paypal's Certificate if you havent already and save a copy of your Certificate ID.
![screenshot](https://i.imgur.com/yDXYclx.png)
3. You will need to pass the contents from _all three_ of these files into the correct environment variables (listed below). This is a security measure to prevent your cryptographic keys.

* **EWP_PRIVKEY** - your private key

* **EWP_PUBCERT** - your public certificate that you uploaded to paypal

* **EWP_PAYPAL_PUBCERT** - paypal's public certificate that you downloaded

* **EWP_PRIVKEY_PASS** - your private key's password

If you are just testing your site locally, you may find it useful to create a script like this with the values filled in:

```
#!/bin/bash

export EWP_PRIVKEY_PASS="PASSWORD HERE"
export EWP_PAYPAL_PUBCERT="-----BEGIN CERTIFICATE-----\nMIIDoTCCAw...GiP0PpK48cdF\n-----END CERTIFICATE-----\n"
export EWP_PUBCERT="-----BEGIN CERTIFICATE-----\nMIICrjCCAhegAw...NdQDV1qRk0MSRkR\n-----END CERTIFICATE-----\n"
export EWP_PRIVKEY="-----BEGIN RSA PRIVATE KEY-----\nMIICXgIBA...TsIpfTMw==\n-----END RSA PRIVATE KEY-----\n"

# whatever command you need to run your jekyll site
bundle exec jekyll serve
```
**DO NOT EVER** commit this script to your repository or upload it to your site in any way that would allow it to be downloaded or seen by anyone but you. **ANYONE WITH ACCESS TO THIS SCRIPT WILL BE ABLE TO MODIFY YOUR BUTTON CODE**


If you are deploying to a web host that provides options for environment variables, such as Netlify, then you will need to configure the environment variables as shown below (not all environment variables are shown):

![Netlify Environment Variable settings](https://i.imgur.com/Duf4rtm.png)


**Pay attention to the newlines**. Every private key and certificate needs three newlines in it:
* after `-----BEGIN -----`
* after the key itself
* after `-----END -----`

Because a lot of web hosts will only give you a single-line box for environment variables, you will need to edit your certificate file to make everything fit on one line and add `\n`'s in the three places indicated. If not done correctly, this step can cause the plugin to prevent your site from building and throw a `nested asn1 error`. See [here](https://stackoverflow.com/a/26819868) for more information.




4. Add the following options to your `_config.yml`:
```
paypal_cert_id: [the certificate ID you saved earlier]
paypal_email_address: [your paypal business email]
paypal_sandbox_mode: [true if you want to test using a [sandbox account](https://developer.paypal.com/docs/classic/lifecycle/ug_sandbox/#the-testing-process), false otherwise]
```
3. Make sure you have `name` and `price` values set in the front matter of the page where these buttons will appear. This is where the tag gets the name and price of your item/donation.
4. [Add the tag to your page](https://github.com/MoralCode/Jekyll-EWP/wiki/Tag-Syntax)
6. [Block unencrypted payments on your paypal account](https://developer.paypal.com/docs/classic/paypal-payments-standard/integration-guide/encryptedwebpayments/#blocking-unprotected-and-non-encrypted-website-payments)