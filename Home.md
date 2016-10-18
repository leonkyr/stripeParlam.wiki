The description of the API
1. Provider registration (Stripe Account)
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