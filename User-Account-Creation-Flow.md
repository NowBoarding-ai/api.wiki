To register and activate a new user:

1. Invoke '[User Account :: Create](https://nowboarding.ai/api/#post-/v1/user/account/create)'
   * Two tokens will be sent to the user's email:
     * The short sign in token is 6 digits and expires quickly
     * The long account validation token has a longer expiry date
1. Invoke '[User Session :: Create with Token](https://nowboarding.ai/api/#post-/v1/user/session/createWithToken)'
   * The short sign in token type is 'ACCOUNT_SIGN_IN'
   * The long sign in token type is 'ACCOUNT_VALIDATION'

Once the user signed in with either of the tokens, the field 'UserAccount.status' will have changed from 'UNCONFIRMED' to 'CONFIRMED'. You can follow the verification process to obtain the 'VERIFIED' status.
