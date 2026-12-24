# NextCloud

NextCloud is a free and open source client-server cloud-service.

## Setup

The software can be setup via [Docker](/wiki/docker.md) with the
[NextCloud image](/wiki/docker/nextcloud.md).

When using NextCloud with a specific nginx configuration you have to append
`'overwriteprotocol' => 'https',` to your `config/config.html`.

## Usage

This section addresses various features of NextCloud.

### Clean Trash Bin

NextCloud uses a trash bin by default.
It can reach a quite large size quickly depending on the files that are deleted.
To completely delete the trash bin for a specific user `<user>` run the following command inside the
NextCloud console on the host system.

```sh
php occ trashbin:cleanup <user>
```

To empty the trash bin of all users run the following command.

```sh
php occ trashbin:cleanup --all-users
```

### Configure Trash Bin Retention

The trash bin by default handles the retention of the deleted data automatically.
This can be changed using the following command where `<value>` is the obligation value.

```sh
php occ config:system:set trashbin_retention_obligation --value="<value>"
```

The value `<value>` can be set to define minimum and maximum times to keep the data.
The following table shows various examples of possible configuration.


| Value | Behavior |
|---|---|
| `auto` | Automatic retention (default) |
| `30, auto` | Keep for at least 30 days |
| `auto, 30` | Delete after no more than 30 days |
| `30, 60` | Keep for 30–60 days |
| `disabled` | Disable automatic deletion |


### WebDAV

By default, Nextcloud also runs a WebDAV server which can be accessed easily using a link of the
following form.

```txt
https://<nextcloud instance>/remote.php/dav/files/<user>/<path to folder or file>
```

### Nesting Nextcloud Data of Multiple Servers

By default, it is not possible for one server files to be saved to the folder structure that is
used for another server or to nest data from two or more servers within each other.
This however can be conveniently avoided by using symbolic links
(for example [symbolic links](/wiki/linux/shell.md#symbolic-links-using-ln) in
[Linux](/wiki/linux.md)), which are not by default synchronized to NextCloud.

### Two-Factor Authentication (2FA)

Two-factor authentication (2FA) can be used to protect user accounts in addition to the password.
To use time-based one-time passwords (TOTP), enable the `Two-Factor TOTP Provider` app in the
NextCloud web interface as an administrator or run the following command inside the NextCloud
container if the app is already installed.

```sh
php occ app:enable twofactor_totp
```

If the app is not installed, use `php occ app:install twofactor_totp` instead.
Each user can then configure 2FA in the web interface under `Personal settings` > `Security`.
Enable TOTP, scan the displayed QR code with an authenticator app and enter the generated code
in NextCloud to confirm the setup.
Generate backup codes and store them securely outside NextCloud to retain access if the second
factor is lost.

Administrators can enforce 2FA under `Administration settings` > `Security` for all users or
selected groups.
Make sure that the users have access to a supported second factor before enforcing 2FA.
The 2FA state of a specific user can also be inspected using the following command.

```sh
php occ twofactorauth:state <user>
```

Desktop and mobile clients normally authenticate using the browser-based login flow and retain
an app token rather than requiring a new TOTP code for every synchronization.
2FA protects account authentication but does not prevent the server administrator from accessing
unencrypted data.

### End-to-End Encryption (E2EE)

End-to-end encryption (E2EE) encrypts files on the client before uploading them to NextCloud.
Unlike server-side encryption, it can protect file contents from the server administrator if
trusted clients are used and the recovery phrase remains exclusively with the user.
It does not protect all account data or prevent the administrator from deleting files.

#### Server Setup

Enable the `End-to-End Encryption` app in the NextCloud web interface as an administrator or
install it by running the following command inside the NextCloud container.

```sh
php occ app:install end_to_end_encryption
```

If the app is already installed but disabled, run the following command instead.

```sh
php occ app:enable end_to_end_encryption
```

Restart connected clients if the E2EE option does not appear immediately.
Each user has to set up E2EE individually.

#### Desktop Client

Open the account settings in the NextCloud desktop client and select the option to set up
end-to-end encryption.
Store the displayed recovery phrase (mnemonic) securely outside NextCloud.
If E2EE has already been initialized on another device, use the existing recovery phrase instead.

Create a new empty folder in the synchronized NextCloud directory and wait for it to synchronize.
Right-click the folder in the folder list of the desktop client's account settings and select
`Encrypt` (the exact label may depend on the client version).
Files and subdirectories subsequently added to this folder through an E2EE-capable client are
encrypted automatically.
New folders outside encrypted folders are not encrypted automatically.

#### Android Client

Open the NextCloud app on [Android](/wiki/android.md), open the navigation menu and go to
`Settings` > `End-to-end encryption` to set up encryption, if this option is available.
Depending on the app version, the setup may also be initiated by opening an encrypted folder.
If E2EE has already been set up on the desktop client, enter the same recovery phrase on Android.
Do not reset the existing encryption keys to connect an additional device.

To encrypt a new folder, create an empty folder, open its three-dot menu and select `Encrypt`
if supported by the installed client version.
Folders already encrypted on the desktop do not need to be encrypted again.

#### Encrypting Existing Files

Create an empty folder and enable E2EE before adding any files.
Copy the existing files into this folder locally using the desktop client and wait for the
synchronization to finish.
Verify that the files can be opened on another configured device before deleting the original
unencrypted files.
Old unencrypted copies may still exist in the trash bin, file versions or backups.

Keep the recovery phrase in a secure location independent of the NextCloud account.
Losing all usable keys and recovery information can result in permanent loss of access to the
encrypted files.
For protection against the server administrator, avoid browser-based decryption and use trusted
native clients instead.
Server-side features such as previews and online office editing may be unavailable for encrypted
files.

Further information can be found in the official
[2FA documentation](https://docs.nextcloud.com/server/stable/user_manual/en/user_2fa.html) and
[E2EE documentation](https://docs.nextcloud.com/server/stable/user_manual/en/files/using_e2ee.html).

## Troubleshooting

This section will focus on errors and the fixing of errors of NextCloud.

### `Error occurred while downloading files` on Android Clients

When using [Android](/wiki/android.md) clients for NextCloud the error `Error occurred while
downloading files` can occur.
This error can especially show up when a file or a directory contains a colon (`:`).
[Android](/wiki/android.md) might display them correctly but has problems with downloading and
displaying them which seems to be a problem with file handling and the conversion of file names.
Most notably this error is not reproducible with the [Linux](/wiki/linux.md) or
[Windows](/wiki/windows.md) or the web interface.
Simply renaming files and folders to not include colons fixes the problems most of the time.

### Problem Uploading Files on Android Clients

When using an [Android](/wiki/android.md) client problems may occur regarding uploading files.
Most of the time no error messages are given, but the error can be caused by a colon (`:`) and be
similar to the [previous section](#error-occurred-while-downloading-files-on-android-clients).
Simply renaming files and folders to not include colons fixes the problems most of the time.

### Stuck with `Synchronizing files in local folder`

When the NextCloud client is stuck with in an idle loop that is characterized by a status like
`Synchronizing files in local folder` and/or `Syncing file 0 of <file-number>` where `<file-number>`
is an arbitrarily large number of files.
When checking the logging file in `~/.local/share/Nextcloudoud_sync.log` there won't be any obvious
error messages.
In fact there will only be a sync running without it finishing – unless interrupted manually.

However, this problem can easily be fixed with the following steps.
First the NextCloud instance which is stuck needs to be stopped.

```sh
nextcloud --quit
```

Afterward some files have to be removed.
Firstly delete the cache at `~/.local/share/Nextcloud`.

```sh
rm -rf ~/.local/share/Nextcloud/*
```

And secondly remove the synchronization files in the NextCloud folder.
`<nextcloud-folder>` is the placeholder for that.

```sh
rm -rf <nextcloud-folder>/.sync_*
```

Finally, restart NextCloud and the system should not be stuck anymore.
Please note that after this steps a complete re-check of all files will be due.
This however does not mean that all files will be downloaded or uploaded again.
They will just be checked and only if the local version differs will they be synchronized.

### `An error occurred during the request. Unable to proceed.` when Creating Users

When creating a new user through the `Accounts` section of the NextCloud web interface as an
administrator, the error `An error occurred during the request. Unable to proceed.` can occur.
The web server access log may show an HTTP status code of `403` for a request to `/login/confirm`.
This indicates that the password confirmation request was rejected.

To fix this, log out of the administrator account in the web interface and log back in.
Then try creating the user again.
If prompted for password confirmation, enter the password of the administrator account rather than
that of the new user.

If the error persists, check the response to the `/login/confirm` request in the network tab of the
browser's developer tools and the NextCloud application log (`nextcloud.log`).

### Uploading Large Files Fails with HTTP Error 400

When using NextCloud behind a [reverse proxy](/wiki/reverse-proxy.md) uploads of larger files may
fail with an HTTP status code of `400`.
In the web server access log the creation of the temporary upload directory (`MKCOL`) may succeed
with a status code of `201` but the upload of a file chunk (`PUT`) will fail.
The NextCloud application log (`nextcloud.log`) contains an error similar to the following.

```txt
Expected filesize of 104857600 bytes but read (from Nextcloud client) and wrote (to Nextcloud storage) 96190464 bytes.
```

The example shows that a chunk of 100 MiB was expected but only a part of it was transferred.
When the upload consistently fails after 60 seconds and
[Traefik](/wiki/traefik.md) is used as the reverse proxy this can be caused by its default timeout
for reading requests.
This can be fixed by
[increasing the timeout in Traefik](/wiki/traefik.md#increase-the-timeout-for-uploads).
If uploads fail at different times there may also be other causes (e.g. network or storage
problems).
