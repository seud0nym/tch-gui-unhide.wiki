New features added by `tch-gui-unhide`:

## Broadband
- Card auto-updates and shows today's upload/download volume
- New tabs to show daily and monthly usage history on the WAN and WWAN interfaces
- Added ability to configure a permanent WWAN connection for instantaneous failover

## Chart Cards
- New chart cards showing:
    - CPU utilization
    - RAM, and 
    - WAN Download/Upload Mb/s
- Four separate cards or single summary card

## Devices
- Card auto-refreshes
- Card also shows separately the count of WiFi devices connected via a WiFi Booster (only for devices with EasyMesh installed)
- Device list shows MAC vendor name

## Diagnostics
- Added Traffic monitor tab

## DNS
- Manage custom DNS servers for the device
- Manage ISP DNS servers (enable/disable/add additional)
- Manage DNS rewrites and custom DNS servers by domain
- DNS Hijacking configuration
- Intercept daemon configuration

## Firewall
- Card shows firewall status
- Firewall GUI restructured into tabbed interface showing:
    - Configuration, including advanced firewall settings
    - Firewall Zones and zone traffic control rules
    - User defined rules, which allows you to specify src and/or dest zone, and therefore create incoming, outgoing and forwarding rules in either direction (stock GUI only creates lan->wan forwarding rules)
    - System defined rules
    - System redirect and NAT rules
    - Port forwarding rules (moved from WAN Services)
    - All Packet Filter, NAT, Mangle and Raw rules
    - If NAT Helpers card is hidden, then an extra tab is added to the firewall GUI

## Gateway
- Card now has current device status for:
    - CPU usage
    - free RAM
    - free storage and 
    - temperature
- Screen can now:
    - configure additional NTP servers, and 
    - enable/disable the device NTP server
- The default export file name is changed from *config.bin* to *VARIANT-SERIAL-VERSION@yymmdd.bin* (i.e. it includes the hardware type, serial number, firmware version and the current date)

## Internet Access
- Card auto updates and now shows IPv6 information
- Screen allows you to set the:
    - WAN Supervision mode
    - static IPv6 address (in static connection mode)
    - IPv6 address request configuration (DHCP and PPoE)
    - IPv6 prefix configuration (DHCP and PPoE)
    - enable/disable NAT

## Local Network
- Card now shows IPv6 information
- Screen allows:
    - enabling/disabling of DHCPv6 and SLAAC/RA
    - IPv6 Unique Local Address prefix (FW 18+ only)
    - IPv6 LAN prefix size (FW 18+ only, if prefix assigned by ISP)
    - enabling/disabling sending the device as the NTP Server to client devices over DHCP
    - customisation of the DNS servers sent via DHCP
    - adding static leases to DNS
    - allows static leases without IP addresses
    - send custom (different) IPv4 DNS servers to static leases
    - enable/disable logging of DHCP requests

## Management
- New tab to allow the theme to be changed from within the GUI, allow cards to be hidden or made visible
- New tab to view running processes

## Mobile
- Card shows unread SMS messages count
- Configuration tab shows the device capabilities
- SMS tab now has the ability to send an SMS (not applicable if using the Telstra Backup SIM)
- New Network Operators tab to modify the allowed Mobile Country Code (MCC) and Mobile Network Code (MNC) combinations
- New Auto-Failover tab to configure global settings and failover timeouts

## Packages
- New card to show installed package status and to manage opkg packages

## QoS
- New card showing status of:
    - Bandwidth Shaping
    - Egress QoS
    - System and user defined traffic shapers
    - Ingress QoS
- New tabs for: 
    - Bandwidth Shaping configuration (to eliminate buffer bloat)
    - Egress QoS configuration
    - Ingress QoS configuration
    - QoS Labels configuration
    - QoS Classify Rules configuration
    - QoS Re-classify Rules configuration
    - QoS Queue Scheduling configuration
    - configuring system and user defined traffic shapers

## System Extras
- Now allows you to:
    - configure WAN/AFG SSH access
    - shows server SSH public key and fingerprint
    - manage authorized keys
    - enable/disable iperf service (FW 18+ only)

## Telephony
- Card shows call statistics (number of calls in, missed and out)
- New Dial Plans tab to edit the dial plans
- You can optionally show the decrypted SIP passwords on the Profiles tab

## Time of Day
- Card shows the Wireless Control rule count
- Now correctly applies changes so that they work reliably

## WiFi
- Card auto-updates to reflect SSID status (e.g. when Time of Day Wireless Access Controls rules enable or disable SSIDs)
- SSIDs on the card are grouped by radio (2.4GHz/5GHz), and show current channel number, channel width and any transmission power increase/decrease
- Clicking on an SSID name on the card shows a printable QR Code for remote device configuration
- Transmit power slider modified to allow increasing the power

## WiFi Boosters
- New card for devices with EasyMesh installed

