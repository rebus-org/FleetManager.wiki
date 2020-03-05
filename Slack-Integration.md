To start dispatching alerts to your Slack channels, you need to provide Fleet Manager with one or more webhooks on the form
```
https://hooks.slack.com/services/<????>/<????>/<?????????????>
```
which is what a webhook URL to post a message to a Slack channel looks like.

To be able to provide webhook URLs like that, you need to go through these steps:

1. Create Slack app
1. Enable webhooks
1. Create webhook URL(s)

Let's walk through the steps 🙂

# 1. Create Slack app

Go here 👉 <a href="https://api.slack.com/apps?new_app=1" target="_blank">https://api.slack.com/apps?new_app=1</a> and create an app in the workspace you want to post messages to.

A good name for the app could be "Fleet Manager" 🙂 

# 2. Enable webhooks

Go to the "Incoming Webhooks" item under "Features" and ensure the "Activate Incoming Webhooks" toggle is turned ON.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/alerts/incoming-webhooks.png)

