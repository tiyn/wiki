# NetworkManager

NetworkManager – short NM – is a program to automatically detect and connect to
networks by providing options for various configuration.
It is used to set up [Wi-Fi](/wiki/linux/hardware_%28linux%29.md#wi-fi).

## Setup

NetworkManager can be installed with the `networkmanager` package on most
[Linux distributions](/wiki/linux.md#distributions) which provides daemon as well as `nmcli` a
command line interface and `nmtui` a [terminal](/wiki/linux/system_console.md) user interface for
configuration.
Additionally, `nm-connection-editor` can be installed for a graphical user interface.

After installation, `NetworkManager.service` can be enabled through the
[init-system](/wiki/linux/init.md) (for example
[systemd](/wiki/linux/systemd.md#startstopenabledisable-a-service-and-retrieve-its-logs)).

## Usage

This section addresses the usage of NetworkManager.

### OpenVPN Integration

NetworkManager needs a plugin to work with OpenVPN configurations.
This plugin can be installed with the `networkmanager-openvpn` package.

OpenVPNs `.ovpn` files can then be imported by running
`nmcli connection import type openvpn file <openvpn-file>`.
Afterward they can be modified accordingly.

### Prioritize Connections

Connections can be prioritized so that NetworkManager prefers specific ones over others.
The priority can be configured in the connection profile using `nm-connection-editor` under
`General` -> `Connect automatically with priority`.
Higher values indicate a higher automatic connection priority, with `0` being the default.

### Connect to Two Wi-Fi Networks Simultaneously (Dual-STA)

Dual-STA allows a single physical Wi-Fi adapter to connect to two independent wireless networks.
One connection can be used as the default internet connection while the other is used for specific
[IP addresses](/wiki/ip_address.md) (for example for microcontrollers or gaming services).

#### Prepare the Wi-Fi Interfaces

Dual-STA support is required from both the adapter and its driver (MediaTek MT7925, for example).
Installation of the corresponding driver/firmware and the [iw](/wiki/linux/iw.md) package may be
necessary.
The supported interface combinations can be checked using the following command.

```sh
iw list | grep -A 10 "valid interface combinations"
```

A suitable combination allows two managed interfaces and preferably two different channels.
For the initial setup, a virtual interface can be created as described in
[the iw entry](/wiki/linux/iw.md#create-a-temporary-virtual-wi-fi-interface-manually).
Persistent availability across reboots can be configured, which is also described in
[the iw entry](/wiki/linux/iw.md#create-a-virtual-wi-fi-interface-on-boot).

The primary interface is referred to as `<primary-interface>` (for example `wlp3s0`) and the virtual
secondary interface as `<secondary-interface>` (for example `wlan-virt`).

It is important that the interfaces are managed.
This can be checked using the following command.

```sh
nmcli device status
```

If needed, an unmanaged secondary interface can be made managed by NetworkManager.

```sh
sudo nmcli device set <secondary-interface> managed yes
```

#### Configure the Connections

The connection profiles can be created or edited in `nmtui` under `Edit a connection`.
Each profile is assigned to its respective interface through its `Device` field
(`<primary-interface>` or `<secondary-interface>`).

In the secondary connection's profile, `Never use this network for default route` has to be checked
under both `IPv4 CONFIGURATION` and `IPv6 CONFIGURATION` using the space bar.
This option has to remain unchecked in the primary connection's profile.

Specific IP addresses can be routed over the secondary connection by adding static routes under
`IPv4 CONFIGURATION` -> `Routing` -> `Edit` -> `Add`.

The required `Destination/Prefix` specifies the target address or subnet in CIDR notation, for
example `1.1.1.1/32` for a single IPv4 address (`/128` for IPv6).
An entire subnet can be routed by specifying its network address and prefix length, for example
`192.168.20.0/24` (all 256 IPv4 addresses from `192.168.20.0` to `192.168.20.255`) or
`2001:db8:20::/64` for IPv6.

`Next Hop` can be left empty if the destination is directly reachable within the secondary network's
local subnet.
Otherwise, the gateway address `<secondary-gateway>` (for example `192.168.10.1`) of the
secondary network is specified as the next hop.
The DHCP-assigned IPv4 gateway of the secondary network can be determined after connecting with the
following command.

```sh
nmcli -f DHCP4.OPTION device show <secondary-interface> | grep routers
```

If the gateway changes, the Next Hop has to be updated accordingly.
Further routes can be added as needed, with IPv6 destinations being configured in the IPv6 section.

`Metric` is optional and can be left empty to use the default metric.
A custom value (for example `100`) can be used to prioritize competing routes with the same destination
prefix, with lower values being preferred.

After the changes have been saved, the affected profiles can be disconnected and reconnected via
`Activate a connection`.
`Automatically connect` can be enabled if desired.
The static routes apply to the individual connection profile and are removed automatically when it
is disconnected, allowing traffic to fall back to the primary connection if the destination is
reachable there.
Other profiles using the same interface remain unaffected.

Routing is based on IP addresses rather than URLs.
Different subnets are preferable for the two connections.
If the secondary connection's DNS is not needed, `Ignore automatically obtained DNS parameters` can
be checked for IPv4/IPv6.

#### Verify the Routing

The routing can be verified using the following commands, where `<secondary-destination>` (for
example `1.1.1.1`) is an address routed through the secondary connection and `<other-destination>`
(for example `8.8.8.8`) is not covered by its static routes.

```sh
nmcli device status
ip route get <secondary-destination>
ip route get <other-destination>
```

The first destination is expected to use `<secondary-interface>` and the other
`<primary-interface>`.

## Troubleshooting

This section focuses on the troubleshooting of situations where the system does not connect
correctly.

### Restarting and Reenabling Wi-Fi

The [systemd](/wiki/linux/systemd.md) service can be restarted and Wi-Fi enabled using the following
commands.

```sh
systemctl restart NetworkManager
nmcli radio wifi on
```

If the error still persists afterward it may be useful to also restart WPA Supplicant as explained
[in the corresponding section of its entry](/wiki/linux/wpa_supplicant.md#restarting-wpa-supplicant).
