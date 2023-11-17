Search requests within NowBoarding are fully asynchronous, so they require the use of a WebSocket. Here's the flow of APIs that are required to invoke.

* [StaySearch :: Create](https://nowboarding.ai/api/#post-/v1/stay/search/create)
* [EntityNotification :: Register](https://nowboarding.ai/api/#post-/v1/entity/notification/register)
* [StaySearchOffer :: List](https://nowboarding.ai/api/#get-/v1/stay/search/offer/list)

### StaySearch :: Create

The important parameters are: day, length, dayFrom and dayTill.

### EntityNotification :: Register


### StaySearchOffer :: List