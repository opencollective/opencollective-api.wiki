If you're setting up a local demo instance of OpenCollective.com, you may find these pointers helpful:

### Q: How do I create a host organization?

A host organization is just a regular organization with a Stripe account attached. Here are some test credentials taken from [`/test/dbdumps/opencollective_dvl.pgsql`](https://github.com/opencollective/opencollective-api/blob/master/test/dbdumps/opencollective_dvl.pgsql)

#### Test keys for Stripe
| Account | Publishable key | Secret key |
|:-:|:-:|:-:|
| #1 | `pk_test_l7H1cDlh2AekeETfq742VJbC` | `sk_test_iDWQubtz4ixk0FQg1csgCi6p` |
| #2 | `pk_test_OSQ8IaRSyLe9FVHMivgRjQng` | `sk_test_Hcsz2JJdMzEsU28c6I8TyYYK` |

### Q: How do I enable applications on a host organization?

Add in the settings column of the organization collective this: `{ "apply": true }`

### Q: What's an example of a preconfigured host org/collective in the sample DB dump?

Lookup `brusselstogetherasbl` slug in the `Collectives` table to see its settings and the `ConnectedAccounts` linked to it.