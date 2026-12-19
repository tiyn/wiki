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

[Manually created virtual Wi-Fi interfaces](#create-a-temporary-virtual-wi-fi-interface-manually)
are reset on boot.
A systemd service can create them automatically at every boot.

For this, a service file has to be created which needs various variables.
The existing interface `<existing-interface>` (for example `wlp3s0`) can be identified with the
following command.

```sh
iw dev
```

The additional virtual interface is named `<virtual-interface>` (for example `wlan-virt`), with
`<mode>` specifying the interface type (for example `managed` for a Wi-Fi client).
The corresponding `<device-unit>` (for example `sys-subsystem-net-devices-wlp3s0.device`) can be
determined using the following command.

```sh
systemd-escape --path --suffix=device /sys/subsystem/net/devices/<existing-interface>
```

Finally, the service file can be created at `/etc/systemd/system/<service-name>` (for example
`virtual-wifi.service`).

```txt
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

After rebooting, the service and interface can be verified using the following commands.

```sh
systemctl status <service-name>
iw dev
```
