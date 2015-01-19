### Providers: Setup Facebook

To use Facebook credits you'll need to register an **Application** in the [Developer Center](http://developers.facebook.com/apps). 

From the Developer Center, go to the application you'd like to connect with Onscribe.

### Settings

In the settings page there are two areas of interest, as shown below: 

![settings](http://cdn.onscri.be/media/docs/facebook-stage1.png)

First, you'll need to add ```onscri.be``` as an accepted app domain:

![app domain](http://cdn.onscri.be/media/docs/facebook-stage1-a.png)

Then you'll need to add (or update) the canvas app, and set the url to Onscribe: 

![canvas url](http://cdn.onscri.be/media/docs/facebook-stage1-b.png)

Note that if you're already using your Facebook canvas and don't want to update this URL, simply make a new application just to handle the subscriptions. 


### Payments

Switch to the payments section, as seen here: 

![payments](http://cdn.onscri.be/media/docs/facebook-stage2.png)

After selecting your company at the top, enable both callback options available, for payments and subscriptions, and enter ```https://onscri.be/order/update/facebook``` as the URL value:

![subscription callback](http://cdn.onscri.be/media/docs/facebook-stage2-a.png)

If the callback isn't setup your users will still be able to subscribe but Onscribe will not be notified if they modify their subscription outside of Onscribe (for example from the Facebook account settings). 


### Credentials

Final step, back to the settings page to pick up the credentials and complete the integration:

![settings](http://cdn.onscri.be/media/docs/facebook-stage3.png)

At the top you'll find the credentials Onscribe needs to connect with the Facebook app:

![App ID and Secret](http://cdn.onscri.be/media/docs/facebook-stage3-a.png)

Simply copy the two  fields (key/secret) and paste them in the corresponding fields when creating a new provider at Onscribe:

![New provider form at Onscribe ](http://cdn.onscri.be/media/docs/facebook-stage3-b.png)

As usual, this is a one-time setup. You are now able to use this Facebook provider in any number of products :)


### Notes

If you want to stop using Onscribe in the future you can freely reset the secret and eliminate any possible security breach. 


