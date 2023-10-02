# NowBoarding APIs Wiki

The goal of this wiki is to document the different APIs and flows on NowBoarding's platform.

## User APIs
* Public if 'visibility' of the account is PUBLIC, otherwise private
* [[Creating an account and Validating an account|User-Account-Creation-Flow]]
* [[Session Initialization|User-Session-Flow]]

### User Account APIs
* Private to the user
* UserAccount.id == User.id

### User Profile APIs
* Public if 'visibility' of the account is PUBLIC, otherwise private
* UserProfile.id == User.id

### User Session APIs
* Private to the user
* UserSession.userId == User.id

## Supplier APIs

## Stay Listing APIs

