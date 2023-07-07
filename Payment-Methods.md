## Invoices Section (Merchant Side)
The `Invoices` section can be found on every payment method. It allows you to test StrikeOut (all active methods) or a specific payment method's settings and generate invoices. The forms in this section consists of the following fields:

![Invoice Page](https://tributecps.com/strikeout/doc/img/invoices-400.png)

## Bitcoin (Customer Side)

StrikeOut uses a built-in client checkout system for Bitcoin lightning payments. Here's how it works:

### Invoice awaiting payment
When a customer makes a Bitcoin lightning payment, they are directed to a page displaying a lightning invoice. On this page, customers have several options:

* Scan the QR code with their wallet
* Copy and paste the invoice into their wallet
* Open their wallet app if it is set to handle `lightning:` links

Additionally, a countdown timer indicates the time remaining until the invoice expires (This varies on Bitcoin Payment Method).

![Client Invoice](https://tributecps.com/strikeout/doc/img/client-inv1-400.png)

### Expired Invoice
If an invoice expires, the customer is presented with an option to renew the invoice. Alternatively, they can simply click the back button on their browser.

![Expired Invoice](https://tributecps.com/strikeout/doc/img/client-exp-inv1-400.png)

### Paid Invoice
Once the customer successfully completes the payment, a green checkmark confirms the payment. They can then click the continue button to proceed to the page specified in the configure settings on the StrikeOut page or the page provided at the time of invoice creation. It's important to note that the customer's payment wallet will typically display a PAID status as well.

![Paid Invoice](https://tributecps.com/strikeout/doc/img/client-paid-inv1-400.png)