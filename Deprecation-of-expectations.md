In previous versions of bidpom, it was necessary to specify an expectation when:
* instantiating the `SignIn` page object
* calling the `click_sign_in_returning_user` method of the `SignIn` page object

This was done by passing an argument into the `expect` argument of the constructor or the `click_sign_in_returning_user` method. This requirement for an expectation has now been deprecated. You do not need to pass anything into the `expect` argument, and bidpom will determine the correct course of action. To maintain backwards compatibility, for now, it is still possible to pass something into this argument, but it will be ignored.

As this feature is now deprecated it is recommended that it not be used, and that it be removed from existing code that uses bidpom as it may be removed entirely in the future.
