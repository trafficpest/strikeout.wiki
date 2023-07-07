## Invoices Section (Merchant Side)
The `Invoices` section can be found on every payment method. It allows you to test StrikeOut (all active methods) or a specific payment method's settings and generate invoices. The forms in this section consists of the following fields:

![Invoice Page](https://tributecps.com/strikeout/doc/img/invoices-400.png)

### Name
This field represents the payee name that will be displayed in the invoice description. If left blank, it will default to `Customer`.

POST & GET value: `name`

### Reference
Use this field to reference a transaction. Webhook plugins, such as the frontaccounting one, utilize this field to apply payments to a specific customer.

POST & GET value: `custId`

### Action URL
This field allows you to specify the URL where the customer should be redirected after completing the payment. If no value is set, the customer will be redirected to the default URL you configured on the StrikeOut page.

POST & GET value: `action_url`

### Amount
This is the only required field to generate an invoice. Enter the amount in USD. If a non-numeric value is entered, StrikeOut will not generate an invoice.

POST & GET value: `amount`

You can send these values to the installation's root `checkout.php` page, which will display active payment options for the client. Alternatively, you can send them directly to a specific payment method's page, for example, `your-hostname/strikeout/methods/paypal`. You can refer to the following HTML form examples to understand how to generate a transaction from your website.

## Using Strikeout

## Invoice Page (Client Side)

### Invoice awaiting payment
Standard Bitcoin fare here. Client gets a page with a lightning invoice that the can scan with their wallet, copy and paste into wallet, or open wallet if they have an app set to open `lightning:` links. It also has a countdown till the invoice expired (2 mins)

![Client Invoice](https://tributecps.com/strikeout/doc/img/client-inv-400.png)

### Expired Invoice
Has Option to renew the invoice or client could just click back on their browser

![Expired Invoice](https://tributecps.com/strikeout/doc/img/client-exp-inv-400.png)

### Paid Invoice
Shows a green check to confirm payment to the customer. There is a continue button to advance to the page set in `configure` StrikeOut page. Note: Customer's payment wallet will usually show a PAID state as well

![Paid Invoice](https://tributecps.com/strikeout/doc/img/client-paid-inv-400.png)