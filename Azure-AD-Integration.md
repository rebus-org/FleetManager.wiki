To start using your own Azure AD to authenticate users for Fleet Manager, you need to go through a few steps:

1. Create an App Registration
1. Configure redirect URI and token type
1. Provide IDs

This page will walk you through the steps.

## 1. Create an App Registration

An "App Registration" in AD is an area dedicated to one specific application, which can then leverage AD to authenticate its users. It's natural then, that we start out by creating an App Registration for Fleet Manager:

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad.png)

You don't _have_ to, but giving it a nice picture doesn't hurt. 🙂 

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad2.png)

## 2. Configure redirect URI and token type

To guarantee that it's only possible for your AD to pass tokens to pre-approved applications, you need to configure a redirect URI in your App Registration.

You do that by going to the "Authentication" item and locate the "Web" portion of the area to the right. 

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad7.png)

If you're using the cloud-hosted Fleet Manager, the redirect URI should be `https://manager.rebus.fm`. If you're hosting your Fleet Manager locally, it should be whatever root URL you're punching into the browser to load it.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad6.png)

Moreover, as shown above, you must check the "ID tokens" options, which means that the Fleet Manager app (which is a SPA) gets the resulting token in its own JavaScript-hands, making it possible to pass it to the Fleet Manager backend.


## 3. Provide IDs

When it's done, Fleet Manager must be configured with appropriate Azure AD auth settings containing the following two IDs: Tenant ID and Client ID.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad3.png)

If you're on the cloud-hosted Fleet Manager, simply get in touch and we'll set it up for you. 🙂 
