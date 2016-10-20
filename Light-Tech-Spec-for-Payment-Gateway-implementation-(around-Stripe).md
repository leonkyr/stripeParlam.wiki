The description of the API
# Provider
## Provider registration (Stripe Account)
POST /pay/account/create
```
{
    country: "US",
    email: "test@email.com"
}
```
[Code](https://github.com/leonkyr/stripeParlam/blob/master/app/account-creator.js) that uses this data 
```
return stripe.accounts.create({
                country: model.country,
                managed: true
            });
```

## Webhook to receive information requests from Stripe
You need to setup in the console of Stripe the publicly accessible uri to receive the web hooks for account.updated event
POST /webhook/account/update
Response should be HTTP OK 200, in the JSON you will find the missing fields for account updated event
Example to learn the JSON is [here](https://github.com/leonkyr/stripeParlam/blob/master/routes/webhooks.js).

All information should be uploaded to Stripe until the status is verified.

## Show the list of payout options
GET /pay/account/payment-options?accountId={accountId}&type=bank-account|debit-card|all
Response should be enough to build the UI. It can be similar to the following
```
[
      {
        "id": "ba_18u1IUJ6m0aiknMBHFQaTWOj",
        "object": "bank_account",
        "account": "acct_18rsqhJ6m0aiknMB",
        "account_holder_name": "Jane Austen",
        "account_holder_type": "individual",
        "bank_name": "STRIPE TEST BANK",
        "country": "US",
        "currency": "usd",
        "default_for_currency": false,
        "fingerprint": "sSZ2yLp0EZTH17cF",
        "last4": "6789",
        "metadata": {
        },
        "routing_number": "110000000",
        "status": "new"
      },
      {...},
      {...},
]
```
The code is [here](https://github.com/leonkyr/stripeParlam/blob/master/app/payment-account-retriever.js)

## Add payout account
PUT /pay/account/payment-options
```
{
    "accountId" : "stripe-account-id",
    "token": "btok_u5dg20Gra"
}
```
Can be something similar to [this](https://github.com/leonkyr/stripeParlam/blob/master/app/payment-account-creator.js)

## Delete payout account
DELETE /pay/account/payment-options
```
{
    "accountId" : "internal-account/provider-id",
    "token": "btok_u5dg20Gra"
}
```

# Customer
## Create a customer
In order to create a customer object, you need first create a token and then create a customer. A customer can have multiple cards and bank accounts as a source.
POST /pay/customer
The request is
```
{
  token: "tok_asdasdasd",
  email: "customer@example.com",
  customerId: "optional customer id for repeat customer, internal customer id and not the Stripe's one"
}
```
The same endpoint is used to add sources to a customer.
Sample Stripe implementation.
```
stripe.customers.create({
  description: 'Customer for madison.martin@example.com',
  source: "tok_194t4JCCCBCgXzM8KRYYyYQK" // obtained with Stripe.js
}, function(err, customer) {
  // asynchronously called
});

stripe.customers.createSource(
  "cus_9O44uc9BZeStn1",
  {source: "tok_194t4JCCCBCgXzM8KRYYyYQK"},
  function(err, card) {
    // asynchronously called
  }
);
```
## Get customer's payment options
GET /pay/customer/payment-options?customerId={customerId}&type=bank-account|debit-card|all
Response should be enough to build the UI. It can be similar to the following
```
[
      {
        "id": "ba_18u1IUJ6m0aiknMBHFQaTWOj",
        "object": "bank_account",
        "account": "acct_18rsqhJ6m0aiknMB",
        "account_holder_name": "Jane Austen",
        "account_holder_type": "individual",
        "bank_name": "STRIPE TEST BANK",
        "country": "US",
        "currency": "usd",
        "default_for_currency": false,
        "fingerprint": "sSZ2yLp0EZTH17cF",
        "last4": "6789",
        "metadata": {
        },
        "routing_number": "110000000",
        "status": "new"
      },
      {...},
      {...},
]
```
The similar code is [here](https://github.com/leonkyr/stripeParlam/blob/master/app/payment-account-retriever.js)

## Delete a payment source for a customer
DELETE /pay/customer/payment-options
```
{
    "customerId" : "insternal-customer-id",
    "token": "btok_u5dg20Gra"
}
```