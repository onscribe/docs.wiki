### Providers: Setup Coinbase

To use [Coinbase](http://coinbase.com) you'll need to register for an account with the service. Also note that your subscribers need an active account with Coinbase before they can complete a subscription with this provider.

### API keys

Once you login to [Coinbase Accounts](https://www.coinbase.com/accounts), visit the API keys page:

```
https://www.coinbase.com/settings/api
```

![Register API key](http://cdn.onscri.be/media/docs/coinbase-setup-01.png)

Here you'll find the credentials Onscribe needs to connect with the Coinbase API. Focus on the production keys, the development keys cannot generate payments.

![Permissions](http://cdn.onscri.be/media/docs/coinbase-setup-01a.png)


![production keys](http://cdn.onscri.be/media/docs/coinbase-setup-02.png)

If you want to stop using Onscribe in the future you can freely reset the key / secret from this page and eliminate any possible security breach. 

Here is the regular view of the platform settings: 

![Application settings](http://cdn.onscri.be/media/docs/coinbase-setup-03.png)

Firstly, you'll need to set the website url to Onscribe, by entering ```https://onscri.be/``` as the value:

Set this back to Onscribe, otherwise your users will not be able to complete a subscription. This is the url you need to use: 

That's it! You are now ready to create your Coinbase provider in Onscribe, using the credentials you noted down: 

```
http://onscri.be/provider/create
```
![Onscribe Coinbase Provider](http://cdn.onscri.be/media/docs/coinbase-setup-04.png)

As usual, this is a one-time setup. You are now able to use this Coinbase provider in any number of products :)


### Notes

* Coinbase uses the concept of a _button_ for subscriptions. Buttons are automatically created for you by Onscribe, using your product info.

