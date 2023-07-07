## Invoices Section (Merchant Side)
The `Invoices` section can be found on every payment method. It allows you to test StrikeOut (all active methods) or a specific payment method's settings and generate invoices. The forms in this section consists of the following fields:

![Invoice Page](https://tributecps.com/strikeout/doc/img/invoices-400.png)

## Invoice Page (Client Side)

### Invoice awaiting payment
Standard Bitcoin fare here. Client gets a page with a lightning invoice that the can scan with their wallet, copy and paste into wallet, or open wallet if they have an app set to open `lightning:` links. It also has a countdown till the invoice expired (2 mins)

![Client Invoice](https://tributecps.com/strikeout/doc/img/client-inv1-400.png)

### Expired Invoice
Has Option to renew the invoice or client could just click back on their browser

![Expired Invoice](https://tributecps.com/strikeout/doc/img/client-exp-inv1-400.png)

### Paid Invoice
Shows a green check to confirm payment to the customer. There is a continue button to advance to the page set in `configure` StrikeOut page. Note: Customer's payment wallet will usually show a PAID state as well

![Paid Invoice](https://tributecps.com/strikeout/doc/img/client-paid-inv1-400.png)