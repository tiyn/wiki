# MariaDB

[MariaDB](https://mariadb.org/) is a free and open-source relational database management
system and a fork of MySQL.

## Setup

MariaDB can be installed directly on [Linux](/wiki/linux.md) and [Windows](/wiki/windows.md)
as described in the
[official installation guide](https://mariadb.com/docs/server/mariadb-quickstart-guides/installing-mariadb-server-guide).
On Linux it can often be installed using the system's
[package manager](/wiki/linux/package_manager.md) (e.g. the `mariadb-server` package on Debian and
Ubuntu).

Additionally, the software can be setup via [Docker](/wiki/docker.md) with the
[mariadb image](/wiki/docker/mariadb.md).

## Troubleshooting

This section will focus on errors and the fixing of errors of MariaDB.

### Incorrect Definition of System Tables after an Update

After updating MariaDB the system tables may not yet be updated to the new version.
This can result in errors like `Incorrect definition of table mysql.column_stats` or
`Cannot load from mysql.proc. The table is probably corrupted (1728)`.
Additionally, `mariadb-dump` may fail with error `1577` regarding the event scheduler.

Before updating the system tables stop the applications using the database and create a backup.
If a database dump fails shut down MariaDB and back up the complete data directory instead.
When using Docker the
[mounting point of the database volume](/wiki/docker.md#find-the-container-and-the-mounting-point-of-a-volume)
can be used for this while the database container is stopped.
Afterward start MariaDB and update the system tables using the following command.
Run it with sufficient permissions on the host or within the database container when using
[Docker](/wiki/docker.md) as described in the
[corresponding section](/wiki/docker.md#execute-commands-in-running-containers).

```sh
mariadb-upgrade -u root --force
```

If the root user requires a password append the `-p` flag.
If the password is available in an environment variable (for example `MYSQL_ROOT_PASSWORD`) the
option `--password="$MYSQL_ROOT_PASSWORD"` can be used instead.
On Linux it may also be necessary to run the command with `sudo`.
If the upgrade was successful restart the database and the applications using it.
When using the Docker image required upgrades can be performed automatically by setting
`MARIADB_AUTO_UPGRADE=1` as described in the
[Docker image entry](/wiki/docker/mariadb.md#environment-variables).
