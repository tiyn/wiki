# fido2-token

[fido2-token](https://developers.yubico.com/libfido2/Manuals/fido2-token.html) is a command-line
tool for managing [FIDO2](/wiki/fido2.md) security keys.

## Setup

On most [Linux-based systems](/wiki/linux.md) `fido2-token` is provided by the `fido2-tools`
package, which automatically installs the required `libfido2-1` (or respectively `libfido2`)
library.

## Usage

This section addresses the usage of fido2-token.

### Set a FIDO2 PIN

To set a PIN on a FIDO2 security key, run the following command.
Replace `/dev/hidraw0` with the device path of the connected key.

An easy way to identify the device is to run `ls /dev/hidraw*` before and after connecting the
security key and compare the results.

```sh
fido2-token -S /dev/hidraw0
```

### Reset a FIDO2 Security Key

Resetting a FIDO2 security key permanently deletes its FIDO2 credentials and PIN.
This cannot be undone afterwards.

```sh
fido2-token -R /dev/hidraw0
```

A reset may only be permitted shortly after reconnecting the key and may require physical
confirmation, depending on the device.
