LinkResult is an enum class containing:

* `MustProvidePhoneNumber` - no phone number on the account
* `MustRemovePhoneNumber` - a phone number is already on the account
* `MustConfirmEmail` - user need to click link from confirmation email
* `AwaitingFinalization` - must provide an SMS code
* `GeneralFailure` - general failure
* `AuthenticatorPresent`
