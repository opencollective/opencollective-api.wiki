# Stripe backend

## Model to Stripe

### StripeAccount

The StripeAccount model represents the receiving part of a donation, the host account.The info is acquired during the Stripe OAuth on the `app`. We will explain the concept of connected account below

- `StripeAccount.accessToken` -> Connected Account `access_token` (`sk_`)
- `StripeAccount.refreshToken` -> Connected Account `refresh_token` (`rt_`)
- `StripeAccount.stripePublishableKey` -> Connected Account `stripe_publishable_key` (`pk_`)
- `StripeAccount.stripeUserId` -> Connected Account `stripe_user_id` (`acct_`)


### Card

Card is created during the donation process.

- `Card.token` -> Token to create charge or customer, created from Stripe Checkout frontend (`tok_`)
- `Card.serviceId` -> Customer id inside a Connected Account `customer.id` (`cus_`)


### Subscription

Subscription is a wrapper around the Stripe subscription model.

- `Subscription.stripeSubscriptionId` -> Subscription id inside a Connected Account for a customer (`sub_`)


## Connected Accounts

The StripeAccount represents a Connected Account. It is a Stripe abstraction that we use to avoid managing host accounts ourselves. With this approach, the host can simply connect an exisiting Stripe account and use her/his dashboard.

Fetching data from a connected account is trickier than it seems. You can't simply search for an event or a customer from the main dashboard (from OpenCollective perspective). You need to find it inside the connected account. On the dashboard, you need to view the dashboard as the connected account (`https://dashboard.stripe.com/${connectedAccountId}/`) and click `View dashboard as`.

On the code side, we use the same approach as well. For exeample, to fetch an event we do in the webhook:

```js
app.stripe.events.retrieve(event.id, {
  stripe_account: account.id // will not find the event without this
})
```


Also we can create a charge in behalf of a connected account by using the `StripeAccount.accessToken`.

```js
// Instantiate Stripe client with connected account secret key
const stripe = Stripe(stripeAccount.accessToken);

stripe.charges
  .create({
    amount: amount,
    currency: currency,
    customer: card.serviceId,
    description: 'One time donation to ' + group.name,
  });

```


## Relationships

- User (host) has a StripeAccount. The stripe account of the host will be used for as the recipient of a donation.
- User.Card (created on the fly) send money to Host.StripeAccount. Host is defined as UserGroup where `role === 'HOST'`, `GroupId === Group.id`.

## Subscriptions

Here's the flow of a subscription on the API for a brand new user:

[`/wwcode` - frontend]

- `Jeff` wants to donate `5 USD monthly` to `WWCode`
- `Jeff` fills in the Stripe Checkout form that will send a token to our API (`POST /groups/:groupid/payments`)

[`/groups/:groupid/payments` - api]

- Fetches the Group StripeAccount by getting the host.StripeAccount (see ##relationships) and instantiate the Stripe client for the connected account. All the Stripe operations from that point on will be done on behalf of the Host.
- Create the customer on Stripe
- Create a card attached to `Jeff` and `WWCode` that we can use for future donations
- Get or create a Stripe plan for the subscription (`USD-MONTH-500`)
- Create a new Stripe Subscriptions with plan for the customer (`Jeff` Card.serviceId)
- Create `Transaction` and `Subscription` model in the db
- Send email to `Jeff` and add `Jeff` as `BACKER` to `WWCode`


[`/webhooks/stripe` - api]

- If payment is successful, Stripe will hit our webhook endpoint (`POST /webhooks/stripe`) with a `invoice.payment_succeeded` event immediately to notify us of the first charge.
- Fetches the `Transaction` that has the `stripeSubscriptionId`
  - If not found, it will return a `400` with the following message `Transaction not found: unknown subscription id`
  - If found, it will set the Subscription as active in our db


!!! WARNING: If we get too many failed webhooks, Stripe might shut us down.

Every month, `Jeff` will be charged for his subscription. If the payment is successful, Stripe will hit our webhook and we will create another Transaction that is linked to the previously created Subscription.

### Cancel a subscription

At the moment I am writing this, we don't handle cancelations from the dashboard. If a user cancels a transaction, Stripe will send a webhook event as well. We will need to handle that in the `/webhooks/stripe` route.