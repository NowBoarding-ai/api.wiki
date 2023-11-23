Search requests within NowBoarding are fully asynchronous, so they require the use of a WebSocket. Here's the flow of APIs that are required to invoke.

* [StaySearch :: Create](https://nowboarding.ai/api/#post-/v1/stay/search/create)
* [EntityNotification :: Register](https://nowboarding.ai/api/#post-/v1/entity/notification/register)
* [StaySearchOffer :: List](https://nowboarding.ai/api/#get-/v1/stay/search/offer/list)


## StaySearch :: Create

The important parameters are: day, length, dayFrom and dayTill.
* day: The epoch day for the beginning of the stay
* length: The number of nights the user wish to reserve
* dayFrom: The starting date at where we need to start looking, if the user is flexible
* dayTill: The ending date at where the search engine will stop looking

### Example: Exact dates
* day: 20,000  (2024-10-04)
* length: 7
* dayFrom: (unspecified, will default to 'day', so 20,000)
* dayTill: (unspecified, will default to 'day + length', so 20,007)

### Example: Flexible +/- 3 days
* day: 20,000  (2024-10-04)
* length: 7
* dayFrom: 19,997 (20,000 - 3)
* dayTill: 20,010 (20,000 + length + 3)

### Example: Flexible +10 / -1 days
* day: 20,000  (2024-10-04)
* length: 7
* dayFrom: 19,999 (20,000 - 1)
* dayTill: 20,017 (20,000 + length + 10)

The system will therefore do a search from 'dayFrom' to 'dayTill' for the specified length while understanding the preferred date from the user. That is, if we can't find a better price than the specified 'day' to 'day + length' range, then this is the one that will be returned.


## EntityNotification :: Register

Once a StaySearch entity has been created, there will be multiple batches of results that will be constructed. Once offers are added, an entity notification on that specific StaySearch will be triggered and the value of 'latestOffer' will change. It is important to note that even though 'status' changes to 'COMPLETE', the registration to the entity notification should stay open since this is where personalized offers will be coming.

Once a session is open, you can use this page to debug or peek into the messages:
[WebSocket Test Page](https://nowboarding.ai/api/ws.html)


## StaySearchOffer :: List

Invoke this API to retrieve the results when 'latestOffer' changes within the StaySearch entity. As you may notice, the 'nms' input parameter allows you to fetch only the latest offers that have either be added or changed since the last fetch. This means that if a search returns over 800 results, each call to StaySearchOffer::List will retrieve a certain batch of results. If the 'nms' parameter is not specified, then all the results will be returned. Please re-use the 'nms' value found in the response when invoking the next batch, it acts as a pointer (in time) to allows efficient filtering.
