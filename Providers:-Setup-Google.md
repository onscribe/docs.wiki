1. Before you can use Google Wallet with Onscribe, you'll need to have a **Merchant Account**: [http://wallet.google.com/merchant](http://wallet.google.com/merchant)

2. As an active merchant you can request access to the Checkout API for inApp purchases, here: 
[https://checkout.google.com/inapp/merchant/settings.html](https://checkout.google.com/inapp/merchant/settings.html)

After you signup you can get your API credentials by visiting the same page. 

![Checkout settings](http://cdn.onscri.be/media/docs/google-checkout_settings.png)

***Important:*** Set the ***Postback URL*** to ```https://onscri.be/order/update/google``` so Onscribe receives updates on your subscriptions. If this is not in place users might be **able** to access your content without a valid subscription.

