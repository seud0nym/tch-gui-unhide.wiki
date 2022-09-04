The following GUI Features already exist on the device, but are not enabled by default. `tch-gui-unhide` enables them and makes them visible:

## Gateway 
- Configuration export and import is enabled
    - The export file name is changed from *config.bin* to *VARIANT-SERIAL-VERSION@yymmdd.bin* (i.e. it includes the hardware type, serial number, firmware version and the current date)
- Optionally enables firmware update through the GUI 
    - (**BEWARE! This functionality also does a reset to factory defaults, and you will lose root!**)

## Mobile
- The SMS tab is enabled on the **Mobile** screen

## Devices
- Editing host names is enabled

## Telephony
- The following extra tabs are enabled:
    - Global (Enable/Disable telephony + SIP network provider details)
    - Phone Numbers (Define SIP profiles)
    - Incoming/Outgoing Map (Assign phone numbers to handsets)
    - Service (Configure VoIP services)
    - Statistics
    - Phone Book (Set up contacts)
    - Call Log

## Diagnostics
- The following extra tabs are enabled:
    - Network Connections
    - TCP Dump
    - New Graphs tab for CPU/Network Activity (FW 20+ only)

## IP Extras
- Renamed to **IP Routing**
- Enabled to:
    - show IPv4 Routes
    - allow configuration of IPv4 static routes

## CWMP
- Enabled to show the status of and configure CWMP (only if CWMP is enabled)

## System Extras
- Trigger a BOOTP upgrade 
    - (**BEWARE! Do not press this button unless you know what you are doing!**)
- Turn SSH access on or off for the WAN/LAN
- Configure an external syslog server

## NAT Helpers
- Enable or disable ALG's for FTP, IRC, SIP, PPTP, RTSP, SNMP, TFTP and AMANDA

## Wireless
- The ability to generate a QR Code for configuring **WiFi** has been fixed and made available by clicking on the SSID on the card, or by clicking the button underneath the WiFi password

## xDSL Config
- Enabled to show xDSL core settings
