### Providers: Setup Facebook




…


…


To use Stripe you'll need to register for an account with the service. 

Also note that your subscribers need an active account with Stripe before they can complete a subscription with this provider.

### API keys

Once you login to Stripe Dashboard, visit the API keys page:

```
https://dashboard.stripe.com/account/apikeys
```

![API keys](http://cdn.onscri.be/media/docs/stripe-setup-1.png)

Here you'll find the credentials Onscribe needs to connect with the Stripe API. Focus on the production keys, the development keys cannot generate payments.

![production keys](http://cdn.onscri.be/media/docs/stripe-setup-1a.png)

If you want to stop using Onscribe in the future you can freely reset the secret and eliminate any possible security breach. 

### Application

Switch to the application settings, as seen here: 

```
https://dashboard.stripe.com/account/applications/settings
```

![Application settings](http://cdn.onscri.be/media/docs/stripe-setup-2.png)


First, you'll need to add ```onscri.be``` as an accepted app domain:

Then you'll need to add (or update) the canvas app, and set the url to Onscribe, and enter ```https://onscri.be/``` as the URL value:

![Website URL](http://cdn.onscri.be/media/docs/stripe-setup-2a.png)

Final step, back to the settings page to pick up the credentials and complete the integration:

![Client ID & callback](http://cdn.onscri.be/media/docs/stripe-setup-2b.png)

If the callback isn't setup your users will still be able to subscribe but Onscribe will not be notified if they modify their subscription outside of Onscribe (for example from the Facebook account settings). 

```
https://onscri.be/order/complete/stripe
```
Stripe uses the concept of a _plan_ for subscriptions. Plans are automatically created for you by Onscribe, using your product info.

As usual, this is a one-time setup. You are now able to use this Stripe provider in any number of products :)

