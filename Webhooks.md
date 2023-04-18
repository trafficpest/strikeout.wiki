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

## Plugins
StrikeOut is designed to be able to add plugins and functionality. So you can create the integration that you need while skipping half of the work. If you do create a plugin for a payment integration, please consider sharing it.

StrikeOut comes with two built in plugins they are.

### CSV Payments
Is a simple CSV generating plugin that could allows you to look at a log of payments and download the CSV for easy importing and exporting of accounting data. It was designed to be simple so you could look over the source and see how to make a plugin yourself.

![CSV Payments](https://www.tributecps.com/strikeout/doc/img/csv-400.png)

### FrontAccounting
Frontaccounting is an open source, double entry, web based accounting software. It is the software we use for our business so we created a plugin for it. It is a little more advanced allowing accounting of transactions of deposits and customer accounts receivables. To configure the plugin read the following.

### Configure FA SQL Database
To have access to your company file you first need to enter the appropriate info to link to your database. You can find this information in the root install directory of your frontaccounting install named `config-db.php` The needed feilds are
* Hostname
* Database User Name
* Database User Password
* Database Name
* Company Table Offset 

![Sql Config](https://www.tributecps.com/strikeout/doc/img/config-sql-400.png)

### Configure FA Plugin
If you have properly connected to your company database you will see a new setting field popup to adjust the plugin to your desire. 

![FA Plugin Settings](https://www.tributecps.com/strikeout/doc/img/config-fa-400.png) 

* FA User: 
This is The user name you would like to enter the transactions for you. It is a good idea to create a new user just for strikeout on FrontAccounting.

* Bank Account:
This is what bank account you would like to deposit the Strike to. Chances are you will make an account in the software named Strike or similar then select that.

* Debit Account:
This is the Ledger Account that the transaction will be debited(+) to it will automatically select the debit ledger account associated with the bank account. You shouldn't change this unless you have a special task and know what you are doing.

* Credit Account:
This is the account you will put the credit(-) in to balance the accounts. For example if you want to record sales select your sales account, If clients are issued invoices you would chose your accounts receivables account.

*Account options:
1. Bank Deposit is to just record the strike payment then credit the account desired. Examples would be customer payments issued directly to sales or even a transfer from your `checking account(-)` to your `Strike Account(+)`

2. Customer Payment (Invoice) will match the invoice no given in the `custId` field to an invoice in the database and apply the payment to the appropriate customer account.

3. Customer Payment (Debtor #) will apply the payment to the FrontAccounting `debtor_no` basically FA's version of a customer number unfortunately this number is not easily available.

4. Customer Payment (Tax ID) will match the payment to the client with the corresponding field in FA.

Note: Any `Customer Payment` where the ref is not located will become a `Bank Deposit` in the appropriate account and will be noted in the `fa.log`. You can modify the deposit in Front Accounting to customer and apply it to the appropriate account as needed. 

## Creating Plugins

To create your own plugin, place your `webhook.php` file in the `/webhooks/` directory and create a folder with whatever assets needed for the plugin to work. To be added to the main `index` icon page and  the `nav` menu your plugin folder will need `/folder-name/inc/ui/index-menu.php` and `/folder-name/inc/ui/nav-menu.php` with the content you will to add to the corresponding areas. When a merchant clicks on these links it will navigate them to the root of your folder ie your `index.php`

Basic Plugin Dir Structure
```
Webhooks/
->Your-Dir/
  ->inc/
    ->ui/
      ->index-menu.php
      ->nav-menu.php
  ->index.php
->Your-webhook.php
```
