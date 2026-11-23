# FIDO2

[FIDO2](https://fidoalliance.org/fido2/) is a set of standards for public-key-based authentication.
It can be used for [multi-factor authentication](/wiki/multi-factor_authentication.md) or
passwordless sign-in.

## Setup

On [Linux](/wiki/linux.md), [libfido2](https://github.com/Yubico/libfido2) provides libraries and
command-line tools for interacting with FIDO2 security keys.
The [fido2-token](/wiki/linux/fido2-token.md) entry describes how to
[set up](/wiki/linux/fido2-token.md#set-a-fido2-pin) and
[reset](/wiki/linux/fido2-token.md#reset-a-fido2-security-key) a security key.
Not all FIDO2 applications require libfido2.

## Usage

This section addresses various features of FIDO2.

### FIDO2 Security Keys on Android

On [Android](/wiki/android.md#multi-factor-authentication), [Authnkey](/wiki/android/authnkey.md)
can be used for passkey authentication with compatible FIDO2 security keys over NFC or USB.

The [Token2 Companion App](/wiki/android/token2_companion.md) can be used to manage compatible
security keys, including their FIDO2 settings and stored passkeys.
On supported keys, it can also manage TOTP profiles stored on the key and generate one-time codes
when the key is connected over NFC or USB.
TOTP is an additional feature of some security keys and not part of the FIDO2 standard.

### Use FIDO2 on Linux with DM-Crypt

The usage of a FIDO2-Stick combined with [DM-Crypt](/wiki/linux/dm-crypt.md) is described in the
[corresponding section of the DM-Crypt entry](/wiki/linux/dm-crypt.md#use-fido2-to-unlock-a-volume).

### Lock a Linux Session on FIDO2 Key Removal

An active Linux session can automatically be locked when a FIDO2 security key is removed.
The required setup is described in the
[corresponding systemd section](/wiki/linux/systemd.md#lock-session-when-removing-a-fido2-security-key).
