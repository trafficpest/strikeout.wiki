## Invoice Page (Merchant Side)
The `Invoice` page is to let you test your StrikeOut settings and generate invoices. You can look at the HTML source below to see an example of how to generate a transaction. It has the three fields that follow.

![Invoice Page](https://tributecps.com/strikeout/doc/img/invoices-400.png)

### Name
This is the Payee name that will show on the description of the Lightning Invoice if no name is set it will just say `Customer`

POST value is `name`

### Reference
This is to reference a transaction. Webhook plugins such a the frontaccounting one use this field to apply payments to a specific customer.

POST value is `custId`

### Amount
This is the only field required to generate an invoice. Enter the amount in USD. If a non numeric value is entered Strike will not generate an invoice for you.

POST value is `amount`

These values are sent to `checkout.php` page to generate an invoice.

## HTML form Example 1
This is the invoice page with class info stripped
```
<form action="./checkout.php" method="post">
  <h1>Create Lightning Invoice</h1>
  <label for="name">Name:</label>
  <input type="text" id="name" name="name">
  <label for="custId">Reference:</label>
  <input type="text" id="custId" name="custId" >
  <label for="amount">Amount:</label>
  <input type="text"  id="amount" name="amount" required>
  <input type="submit" value="Invoice">
</form>
```

## HTML form Example 2
Donate form with only amount set as a `number` input type
```
<form action="./checkout.php" method="post">
  <h1>Donate</h1>
  <label for="amount">Amount:</label>
  <input type="number"  id="amount" name="amount" required>
  <input type="submit" value="Donate">
</form>
```

## HTML form Example 3
Pay button with amount set hidden with a Pay With Bitcoin Button. 
```
<form action="./checkout.php" method="post">
  <input type="hidden"  id="amount" name="amount" value="5.00">
  <input type="submit" value="Pay With Bitcoin">
</form>
```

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