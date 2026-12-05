# Amazon

[Amazon](https://www.amazon.com/) is an online marketplace that also provides various other
services.

## Troubleshooting

This section addresses problems with Amazon's services and ways to resolve them.

### Unable to Remove an Authenticator App

When attempting to remove a registered authenticator app from the
[Two-Step Verification settings](https://www.amazon.de/a/settings/approval), the following error may
occur.

```text
There was a problem with your request.
Could not remove this device
```

This can be resolved by completely resetting and reconfiguring
[multi-factor authentication](/wiki/multi-factor_authentication.md).
Before doing so, ensure that the account can still be accessed using the available sign-in and
recovery methods.

1. Click `Disable` in the Two-Step Verification settings.
2. Select `Also clear my Two-Step Verification settings` and confirm the deactivation.
3. Enable Two-Step Verification again and register the desired authentication methods.

This procedure can also be used to change the preferred authentication method from a phone number to
an authenticator app.
The `Change` option next to the phone number only allows changing the phone number itself.
To set an authenticator app as the preferred method, select `Authenticator App` during the new setup
and add the phone number as a back-up method if required.

Verify that signing in with the newly configured authentication method works before deleting any old
entries from the authenticator apps.
