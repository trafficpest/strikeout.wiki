## Subscriptions
In this area you can manage your webhook subscriptions with Strike. A webhook is a communication with your server when an Event is completed. At the time of this writing Strike supports two events.
* invoice.created
* invoice.updated

When you create a subscription in StrikeOut it automatically sets it up for both events even though currently only `invoice.updated` is the only one in use. Possible future webhook plugins will need to utilize the `invoice.created` option.

![Subscription Screenshot](https://www.tributecps.com/strikeout/doc/img/subscriptions-400.png)

### Create Subscription
With this form you can notify Strike what url you want them to send these status events to. Strike states that it requires a server with https, not http. Make sure to have a valid SSL certificate on the server you have StrikeOut installed. 

### Webhooks Available
This table lists the webhooks installed and available in your StrikeOut installation. The application should accurately list the full url address to all `.php` files in the /webhooks/ folder of the app, allowing for easy copy and pasting of the url into the `create subscription` form above it.

### Webhook Subscriptions
This area lists all the currently active subscriptions with Strike. On the far right of the table you will find a `X` to delete the subscription with Strike. The fields shown in the table are
* Strike's Webhook ID
* The Webhook Url
* Webhook API Version
* Webhook Status (1=true)
* Date Created
* Event Types Broadcasted
