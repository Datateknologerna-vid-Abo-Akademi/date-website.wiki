# Subscriptions specification

- Administrators and those with rights can define subscriptions
  1. Definable fields are the price, subscription length (time and scale)
- [Subscriptions](#subscription) are products, [SubscriptionPayment](#subscriptionpayment) entries define subscription activity
- Administrators and those with rights can create subscription payments for users.
  1. The user gets an active subscription accordingly to the [Subscriptions](#subscription)
  2. Paid amount and expiration date is stored for historical reasons in case subscription price changes

## Data models

### SUBSCRIPTION_RENEWAL_SCALES

- SUB_RE_SCALE_DAY = 'day'
- SUB_RE_SCALE_MONTH = 'month'
- SUB_RE_SCALE_YEAR = 'year'

### Subscription

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
|name|CharField|max_length=200, blank=False|
| does_expire |BooleanField|default=True|
| renewal_scale |CharField|[SUBSCRIPTION_RENEWAL_SCALES](#subscription_renewal_scales), blank=False|
| renewal_period |IntegerField|blank=True, null=True|
| price |DecimalField|decimal_places=2, max_digits=9, blank=False|

### SubscriptionPayment

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|--------------------------------------------|------
| member |[Member](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/wiki/Members#member)|__ForeignKey__|
| subscription |[Subscription](#subscription)||
| date_paid |DateField|default=timezone.now, blank=False|
| date_expires |DateField|default=None, blank=True, null=True|
| amount_paid | DecimalField |max_digits=9, decimal_places=2, null=True, blank=True|