Supplier integrations allow connections to Payment Facilitators (PayFac) as well as Channel Managers. The flow to manage an integration is common to all of them, however, its configuration and the available UI elements can be customized. This documentation will refer to ACME as an example of a specific integration. Here are the APIs that is required to be invoked.


* Install a new integration:
  * Supplier Integration: ACME :: Create
* Get or List the installed integrations:
  * [Supplier Integration :: Get](https://nowboarding.ai/api/#get-/v1/supplier/integration/get)
  * [Supplier Integration :: List by Supplier](https://nowboarding.ai/api/#get-/v1/supplier/integration/listBySupplier)  
* Delete an integration, when it's not currently in used:
  * [Supplier Integration :: Delete](https://nowboarding.ai/api/#post-/v1/supplier/integration/delete)


## Supported Supplier Integrations

### Square
#### Important links:
* [Square OAuth API Overview](https://developer.squareup.com/docs/oauth-api/overview)
* [Square Web Payments SDK Overview](https://developer.squareup.com/docs/web-payments/overview)

#### Flow
1. Install the integration using [Supplier Integration: Square :: Add](https://nowboarding.ai/api/#post-/v1/supplier/integration/square/add)
1. Allow the user to click on a link to initiate the OAuth flow
   * [Create the authorization URL](https://developer.squareup.com/docs/oauth-api/create-urls-for-square-authorization#create-the-authorization-url) (Code flow)
      * `url = ${SupplierIntegration.properties.authUrl}`
      * `client_id = ${SupplierIntegration.properties.clientId}`
      * `session = false`
      * `scope = MERCHANT_PROFILE_READ+PAYMENTS_READ+PAYMENTS_WRITE`
      * `state = ${window.crypto.randomUUID()} which is linked to that SupplierIntegration.id`
1. Once the user hits the link and come backs within the app, use [Supplier Integration: Square :: Connect](https://nowboarding.ai/api/#post-/v1/supplier/integration/square/connect) and send the `code` received from the OAuth flow
1. If the connection to Square is working properly, `SupplierIntegration.status` should be `CONNECTED`
1. The connection to Square can be manually tested by issuing a request to [Supplier Integration: Square :: Test](https://nowboarding.ai/api/#post-/v1/supplier/integration/square/test)
1. If the integration is no longer used, it can be fully disconnected from Square by using [Supplier Integration: Square :: Disconnect](https://nowboarding.ai/api/#post-/v1/supplier/integration/square/disconnect)



