# iw

`iw` is a command line utility for configuring Wi-Fi interfaces on [Linux](/wiki/linux.md).

## Setup

The `iw` program is available through many [Linux](/wiki/linux.md)
[package managers](/wiki/linux/package_manager.md) in the `iw` package.

## Usage

This section addresses the usage of iw.

### Create a Temporary Virtual Wi-Fi Interface Manually

A physical Wi-Fi adapter can provide multiple virtual interfaces (VIFs) if the driver supports the
requested interface combination.
The existing interface `<existing-interface>` (for example `wlp3s0`) can be identified with
`iw dev`.
An additional virtual interface `<virtual-interface>` (for example `wlan-virt`) of type `<mode>`
(`managed` for a Wi-Fi client) can be created with the following command.

```sh
sudo iw dev <existing-interface> interface add <virtual-interface> type <mode>
```

The virtual interface can be removed with the following command.

```sh
sudo iw dev <virtual-interface> del
```

The virtual interface is temporary and disappears on reboot.
For persistent availability, [automatic creation on boot](#create-a-virtual-wi-fi-interface-on-boot)
can be configured.

### Create a Virtual Wi-Fi Interface on Boot

Instead of
[creating the temporary interface manually](#create-a-temporary-virtual-wi-fi-interface-manually),
a [systemd](/wiki/linux/systemd.md#startstopenabledisable-a-service-and-retrieve-its-logs) service
can create it automatically at every boot.

For this, a service file can be created at `/etc/systemd/system/<service-name>` (for example
`virtual-wifi.service`).
The interface and mode placeholders correspond to those in the
[manual creation section](#create-a-temporary-virtual-wi-fi-interface-manually).
The corresponding `<device-unit>` (for example `sys-subsystem-net-devices-wlp3s0.device`) can be
determined with the following command.

```sh
systemd-escape --path --suffix=device /sys/subsystem/net/devices/<existing-interface>
```

```ini
[Unit]
Description=Virtual Wi-Fi interface
Requires=<device-unit>
After=<device-unit>

[Service]
Type=oneshot
ExecStart=/usr/bin/iw dev <existing-interface> interface add <virtual-interface> type <mode>
ExecStop=-/usr/bin/iw dev <virtual-interface> del
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

The service can be enabled for subsequent boots with the following commands.

```sh
sudo systemctl daemon-reload
sudo systemctl enable <service-name>
```

After rebooting, the service and interface can be verified.

```sh
systemctl status <service-name>
iw dev
```
