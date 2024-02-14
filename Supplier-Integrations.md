Supplier integrations allow connections to Payment Facilitators (PayFac) as well as Channel Managers. The flow to manage an integration is common to all of them, however, its configuration and the available UI elements can be customized. This documentation will refer to ACME as an example of a specific integration. Here are the APIs that is required to be invoked.


* Install a new integration:
  * Supplier Integration: ACME :: Create
* Get or List the installed integrations:
  * [Supplier Integration :: Get](https://nowboarding.ai/api/#get-/v1/supplier/integration/get)
  * [Supplier Integration :: List by Supplier](https://nowboarding.ai/api/#get-/v1/supplier/integration/listBySupplier)
* Delete an integration, when it's not currently in used:
  * [Supplier Integration :: Delete](https://nowboarding.ai/api/#post-/v1/supplier/integration/delete)
