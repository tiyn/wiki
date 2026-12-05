# Multi-Factor Authentication

Multi-factor authentication – most commonly two-factor authentication or 2FA – is an authentication
method that requires multiple independent factors, usually a password and an additional
authentication factor.

## Using the Smartphone as an Authentication Factor

Smartphones and other [smart devices](/wiki/smart_device.md) are commonly used for multi-factor
authentication because they are devices most people carry with them.
A common method is to generate time-based one-time passwords (TOTPs) using an authenticator app.

On [Android](/wiki/android.md), a commonly used option is
[Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2).
A free and open-source alternative is
[FreeOTP+](https://f-droid.org/packages/org.liberty.android.freeotpplus/), available on
[F-Droid](/wiki/android/f-droid.md) and the
[Google Play Store](https://play.google.com/store/apps/details?id=org.liberty.android.freeotpplus).

Additionally [FIDO2](#using-fido2-keys-as-an-authentication-factor) hardware keys can sometimes be used with
[Android-based](/wiki/android.md) [smart devices](/wiki/smart_device.md).

## Using FIDO2 Keys as an Authentication Factor

[FIDO2](/wiki/fido2.md) security keys can be used as an additional authentication factor or for
passwordless sign-in.
The [corresponding section in it](/wiki/fido2.md#fido2-security-keys-on-android) also describes
their use on [Android](/wiki/android.md).

## Troubleshooting

This section addresses common errors when using multi-factor authentication.

### Incorrect TOTP: Unsynchronized Clock

When a time-based one-time password (TOTP) is rejected as incorrect, the clock of the device
generating the code may not be synchronized.
As TOTP codes depend on the current time, even a small discrepancy can invalidate them.

Enable automatic date and time synchronization on that device, then wait for a new code and try
again.

### Unable to Remove an Authenticator App on Amazon

When removing a registered authenticator app on [Amazon](/wiki/amazon.md), an error may occur.
The procedure for resolving this issue is described in the
[corresponding section](/wiki/amazon.md#unable-to-remove-an-authenticator-app).
