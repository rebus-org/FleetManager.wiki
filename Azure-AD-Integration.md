To start using your own Azure AD to authenticate users for Fleet Manager, you need to go through a few steps:

1. Create an App Registration
1. Configure token type
1. Provide IDs

This page will walk you through the steps.

## 1. Create an App Registration

An "App Registration" in AD is an area dedicated to one specific application, which can then leverage AD to authenticate its users. It's natural then, that we start out by creating an App Registration for Fleet Manager:

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad.png)

You don't _have_ to, but giving it a nice picture doesn't hurt.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad2.png)

## 2. Configure token type

When Fleet Manager then authenticates through your AD, it's important that the right kind of token is passed on to Fleet Manager.

## 3. Provide IDs

When it's done, you need to provide the following two IDs: Tenant ID and Client ID.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/auth/ad3.png)

