Before commencing the installation of tch-gui-unide, you must have [acquired root access](https://github.com/seud0nym/tch-gui-unhide/wiki/Acquire-Root-Access) and have SSH access to your device with a tool such as [PuTTY](https://putty.org/).

1. <a href="#before">Pre-installation Tasks</a>
1. <a href="#install">Installing</a>
1. <a href="#after">Post-installation Tasks</a>

<a name="before"></a>

## Pre-installation Tasks

1. <a href="#download">Download and Extract the Scripts</a>
1. <a href="#harden">Harden Your Root Access</a>
1. <a href="#dns">Optionally Configure Additional DNS Servers</a>
1. <a href="#extras">Optionally Install Pre-requisites for Extras scripts</a>

<a name="download"></a>

### 1. Download and Extract the Scripts

The best location for the scripts on your device is on a USB stick, so that if you need to reset or re-apply the firmware, the scripts will still be available without needing to upload them to the device again. Otherwise, I normally put them in the /root directory (the root user home directory) so they are available as soon as you log in without changing to another directory. /tmp is *not* suitable, as it is cleared on reboot.

There are two ways to download and extract the scripts
1. <a href="#automated">Automated</a>
1. <a href="#manual">Manual</a>

<a name="automated"></a>

#### Automated (Requires internet access)

Download and extract the release archive directly to the device with the following command:
```
 curl -skL https://raw.githubusercontent.com/seud0nym/tch-gui-unhide/master/get | sh -s --
```
The above command will only work if run from device with a supported firmware version that has internet access.

The [`get`](https://github.com/seud0nym/tch-gui-unhide/blob/master/get) script has additional options that you can add after the `--`:
- -d
    - Delete the extracted scripts after copying. (Ignored if neither -r or -u specified.)
- -f version
    - Get the archive for the specified firmware version rather than the archive for the current device.
- -g
    - Run `tch-gui-unhide` after extract. (Ignored if -X specified.)
- -h
    - Run de-telstra after extract. (Ignored if -X specified.)
- -k
    - Keep the downloaded archive after extracting the scripts.
- -r
    - Copy the extracted scripts to the /root directory.
- -u
    - Copy the extracted scripts to the attached USB device, if one is found.
- -v version
    - Get the specified version of the tch-gui-unhide archive, rather than the latest version.
- -X
    - Do NOT extract the archive contents. Download only.

**IMPORTANT**: If the `get` script reports that your bank plan is not optimal, run: `./set-optimal-bank-plan` (*WARNING: This will reboot your device*)

<a name="manual"></a>

#### Manual Download

Alternatively, you can [download](https://github.com/seud0nym/tch-gui-unhide/releases/latest) the release for your firmware version to your computer and then upload it up to your device using WinSCP or equivalent. Run the `tar -xzvf <filename>` command to extract the release files. 

**WARNING**: Do *NOT* use WinZip to extract the files on your PC and then upload them individually - the scripts will not run!

<a name="harden"></a>

### 2. Harden Your Root Access

It is recommended that you apply whatever hardening  and other configuration changes you want to make *before* executing the script, as some features are enabled or disabled depending on the current configuration of the target device.

You can use the the [`de-telstra`](https://github.com/seud0nym/tch-gui-unhide/tree/master/utilities#de-telstra) script to harden and configure your device.

Otherwise, manually apply whatever changes you wish as described on the [Hacking Technicolor site](https://hack-technicolor.readthedocs.io/en/stable/Hardening/).

<a name="dns"></a>

### 3. Optionally Configure Additional DNS Servers

There are 2 different sets of custom DNS Servers: those used by the device itself, and those sent to LAN clients via DHCP.

#### Device DNS Servers
Device custom DNS Servers can be configured on the the DNS card. The DNS servers will be used whenever the device handles a DNS request. For example, by default these devices are configured to send the device IP address to LAN clients with the DHCP request. LAN clients DNS requests are then sent to the DNS servers shows on the DNS card.

#### LAN Client DNS Servers
By default, these devices are configured to send their own IP address to LAN clients via DHCP for DNS resolution by the LAN client. You can also select alternate public DNS servers sent via DHCP from lists on the **Local Network** screen.

If a file called *ipv4-DNS-Servers* and/or *ipv6-DNS-Servers* is found in the directory from which the `tch-gui-unhide` script is invoked, the contents will be added to the lists of DNS Servers on the **Local Network** screen.

The contents of these file are simply the hostname and IP address, which are separated by a space. Multiple servers may be added, each on its own line.

For example, my *ipv4-DNS-Servers* and *ipv6-DNS-Servers* files consists of my main and backup [Pi-hole](https://pi-hole.net/) servers:
```
    Pi-hole 192.168.0.168
    Pi-hole-VM 192.168.0.192
```
```
    Pi-hole fe80::aaaa:bbbb:cccc:dddd
    Pi-hole-VM fe80::1:22:3300:444
```

Once the `tch-gui-unhide` script has been run, these servers will appear in the lists on the **Local Network** screen.

<a name="extras"></a>

### 4. Optionally Install Pre-requisites for Extras scripts

The [extra functionality scripts](https://github.com/seud0nym/tch-gui-unhide/blob/master/extras/README.md) are not incorporated into the main tch-gui-unhide script, because they rely on additional opkg packages being installed.

If you wish to incorporate any of the extra functionality into the GUI, you should install and configure the pre-requisites.

The extra functionality scripts can be also be applied at any time in the future by re-running the `tch-gui-unhide` command.

<a name="install"></a>

## Installing

To apply tch-gui-unhide to your system, simply execute the script:
```
./tch-gui-unhide <options>
```

The script accepts the following options:
- -a 4|5
    - Set the number of cards across on screen width greater than 1200px
    - The default is the current setting, or 4 for first time installs.
- -b y|n
    - Enable (y) or Disable (n) background updating of dashboard cards.
    - The default is the current setting, or (y) for first time installs.
- -t l|n|c|t|m
    - Set a light (*-tl*), night (*-tn*), classic(*-tc*) or default Telstra Classic (*-tt*) or Telstra Modern (*-tm*) theme
    - The default is the current setting, or Telstra Classic if no theme has been applied
- -c b|o|g|p|r|m|M
    - Set the theme highlight colour: *-cb*=blue *-co*=orange *-cg*=green *-cp*=purple *-cr*=red *-cm*=monochrome *-cM*=monochrome (with monochrome charts)
    - The default is the current setting, or *-cm* for the light theme or *-cb* for the night theme
- -i y|n
    - Show (*y*) or hide (*n*) the card icons.
    - The default is the current setting, or *-in* for the light theme and *-iy* for the night theme
- -C n|s|i
    - Keep or remove chart cards: *-Cn*=No Chart Cards will be available *-Cs*=Only the Summary Chart Card will be available *-Ci*=Only the Individual Chart Cards will be available
    - The default is the current setting, or *-Ci* if no theme has been applied
- -h d|s|n|"text"
    - Set the browser tabs title to VARIANT (d), VARIANT-MAC_ADDRESS (s), HOSTNAME (n) or ("text") the specified "text".
    - Default is the current setting
- -d y|n
    - Enable (y) or Disable (n) the default user (i.e. no login required to access the Web interface)
    - The default is the current setting
- -f y|n
    - Enable (y) or Disable (n) Firmware upgrade in the web GUI
    - The default is the current setting
- -l y|n
    - Keep the Telstra landing page (y) or de-brand the landing page (n)
    - The default is current setting, or (n) if no theme has been applied
- -p y|n
    - Use decrypted text field (y) or masked password field (n) for SIP Profile passwords
    - The default is current setting (i.e. (n) by default)
- -v y|n
    - Enable (y) check for new releases and show 'Update Available' button in GUI, or Disable (n)
    - The default is current setting or (y) for first time installs
- -m y|n
    - Minify (y) GUI Lua code (*EXPERIMENTAL!!*)
    - The default is current setting or (n) for first time installs
- -L
    - Do NOT apply a custom logo if found. 
    - Normally, if there is a logo.gif file found in one of: the current directory, /root, or the USB drive, or in a "logo" (case-insensitive) directory in one of those places, it will overwrite the logo in *all* themes.
- -T
    - Apply the theme settings *ONLY*. All other processing is bypassed.
- -x *feature*
    - Download the specified **tch-gui-unhide-xtra.*feature*** script.
    - Specify -x *feature* multiple times to download multiple scripts.
    - **NOTE:** This does NOT download or install the feature pre-requisites! You must do that BEFORE running the script!
- -y
    - Allows you to skip the initial prompt to confirm execution, and automatically responds with **y**
- -r
    - Allows you to revert the *GUI* changes. Configuration changes are **NOT** undone!
- -u
    - Check for and download any updates to the firmware-specific version of `tch-gui-unhide`
- -U
    - Download the latest release, including utility scripts (will overwrite all existing script versions) and then execute `tch-gui-unhide`
- -V
    - Show the release number of this script, the current installed release, and the latest available release on GitHub
- -X
    - Download the latest version of any existing extra feature scripts
- -?
    - Displays usage information

NOTE: Options do not need to be re-specified when re-running the script: state will be 'remembered' between executions (unless you execute with the -r option, which will remove all state information).

The `tch-gui-unhide` script is a short-cut to the actual script for your firmware, which is named `tch-gui-unhide-<version>` (e.g. `tch-gui-unhide-18.1.c`). If you get a "Platform script not found" error running this script, download the correct release for your firmware configuration.

The firmware version will be checked during execution. If it does not match the target version, you will be prompted to exit or force execution. This is **YOUR** decision to proceed.

The script will restart and reload services for which it has modified configuration. Subsequent executions will not re-apply configuration already set correctly, and therefore will not restart services unnecessarily.

<a name="after"></a>

## Post-installation Tasks

### Card Sequencing
`tch-gui-unhide-cards` is an interactive script that allows you to re-order and change the visibility of the cards. When you execute it, it will display the current card configuration. Follow the on-screen prompts to re-order and hide/show cards.

**NOTE:** You must execute `tch-gui-unhide` *BEFORE* running `tch-gui-unhide-cards`!

You execute the script like so:
```
./tch-gui-unhide-cards
```

The screen will then look something like this:
```
tch-gui-unhide-cards

 1 CPU                  2 RAM                  3 WAN Download         4 WAN Upload
 5 DJA0230              6 Broadband            7 Internet Access      8 Mobile
 9 Wi-Fi               10 Wi-Fi Boosters      11 Local Network       12 Devices
13 WAN Services        14 Firewall            15 QoS                 16 Telephony
17 Diagnostics         18 Management          19 Packages            20 Content Sharing
21 Printer Sharing     22 Parental Controls   23 IP Routing          24 Time of Day
25 Relay Setup         26 Eco Settings        27 System Extras       28 NAT Helpers
29 (xDSL Config)

NOTE: Titles in () indicate hidden cards. They will always appear above after the last visible card.
NOTE: 'CWMP' card is only visible if CWMP has NOT been disabled
NOTE: 'CPU' and 'RAM' chart cards REQUIRE the 'DJA0230' card to be VISIBLE
NOTE: 'WAN Download' and 'WAN Upload' chart cards REQUIRE the 'Broadband' card to be VISIBLE
NOTE: 'Internet' card is NOT visible on bridged devices
NOTE: 'Mobile' card is only visible if supported by device and has not been disabled
NOTE: 'xDSL Config' card is only visible on DSL connections

OPTIONS: A single card number between 1 and 29 (you will then be able to choose to move, hide or unhide the card)
         d = order cards by the default sequence
         m = hide all optional feature cards
         v = make all cards visible
         s = order cards by a suggested sequence
         u = undo changes
         a = apply changes and quit
         q = quit without applying changes

Enter one of 1-29/d/m/v/s/u/a/q:
```

This screen displays the cards in the currently configured sequence. Any hidden cards are shown after all visible cards, with their titles in brackets.

When this screen is displayed, you have the following options available:
- *Card number*
    - Enter a card number (between 1 and 24) to access a sub-menu that offers the following options:
        - h
            - Hide the selected card
        - u
            - Unhide the selected card (make it visible)
        - Card number
            - Move the card to the specified position
    - e.g. 
        - To move the *Diagnostics* card to the last position, you would enter *13*, and then *23*. 
        - To hide the *Printer Sharing* card, you would enter *16* and then *h*.
    - To exit from the sub-menu without making a change, just press Enter.
- *d*
    - Re-orders the cards into the stock sequence. All cards are also made visible.
- *m*
    - A minimal card list that hides all optional feature cards.
- *s*
    - Re-orders the cards into a suggested sequence, and hides some rarely used cards.
- *u*
    - Reverts any changes that you have not yet applied during this execution.
- *a*
    - Applies the changes you have made.
- *q*
    - Quits the scripts without saving any changes.
