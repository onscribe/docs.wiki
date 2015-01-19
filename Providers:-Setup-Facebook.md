### Providers: Setup Facebook

To use Facebook credits you'll need a registered **Application** in the [Developer Center](http://developers.facebook.com/apps). 

From the Developer Center, go to the application you'd like to connect with Onscribe.

### Settings

In the settings page there are two areas of interest, as shown below: 

![settings](http://cdn.onscri.be/media/docs/facebook-stage1.png)

First, you'll need to add ```onscri.be``` as an accepted app domain:

![app domain](http://cdn.onscri.be/media/docs/facebook-stage1-a.png)

Then you'll need to add (or update) the canvas app to point to Onscribe: 

![canvas url](http://cdn.onscri.be/media/docs/facebook-stage1-b.png)

Note that if you're already using your canvas app and don't want to update it, simply make a new app just to handle the subscriptions. 


### Payments

Switch to the payments sections, as show bellow: 

![payments](http://cdn.onscri.be/media/docs/facebook-stage2.png)

After selecting your company at the top, enable both callback options available (for payments and subscriptions):

![subscription callback](http://cdn.onscri.be/media/docs/facebook-stage2-a.png)

If this option isn't enabled your users will still be able to subscribe but Onscribe will not be notified if they unsubscribe later from their Facebook account settings. 


### Credentials

Back to the settings page to complete our integration:

![settings](http://cdn.onscri.be/media/docs/facebook-stage3.png)

At the top you'll find the credentials Onscribe needs to connect with your Facebook app

![App ID and Secret](http://cdn.onscri.be/media/docs/facebook-stage3-a.png)

Simply copy the two  fields (key/secret) in their corresponding fields when creating a new provider at Onscribe

![New provider form at Onscribe ](http://cdn.onscri.be/media/docs/facebook-stage3-b.png)

As usual, this is a one-time setup. You are now set to use this Facebook provider in any number of products :)


### Notes

If you want to stop using Onscribe in the future you can freely reset the secret to avoid any possible security breach. 


