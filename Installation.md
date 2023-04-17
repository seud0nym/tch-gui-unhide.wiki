Before commencing the installation of tch-gui-unhide, you must have [acquired root access](https://github.com/seud0nym/tch-exploit/#readme) and have SSH access to your device with a tool such as [PuTTY](https://putty.org/) or your operating system's `ssh` command.

1. [Before Installing](https://github.com/seud0nym/tch-gui-unhide/wiki/Before-Installing)
1. [Installing](https://github.com/seud0nym/tch-gui-unhide/wiki/Installing)
1. [After Installing](https://github.com/seud0nym/tch-gui-unhide/wiki/After-Installing)

## TL;DR
The following is a quick summary of the steps described in the above links.

*Skip any of these steps that you have already done.*

1. Acquire [root access](https://github.com/seud0nym/tch-exploit/#readme) on your device, and ensure it is running a supported firmware version.
1. Download the [latest release](https://github.com/seud0nym/tch-gui-unhide/releases/latest) of tch-gui-unhide for your firmware version (e.g. for a firmware beginning with 20.3.c, download the `20.3.c.tar.gz` file) and copy it to a USB stick.
1. Insert the USB stick into your device and ensure it is the current directory by executing:<br>`cd /mnt/usb/USB-A1/` (your mount directory *may* differ).
1. Extract the scripts by executing (replace `firmware_version` with your firmware version - e.g. 20.3.c):<br>`tar -zxvf firmware_version.tar.gz`
1. Check that your bank planning is optimal by executing:<br>`sh show-bank-plan`
1. If script reports that your bank plan is not optimal, run:<br>`sh set-optimal-bank-plan`<br>(*WARNING: This will reboot your device*)
1. Harden root access and disable un-needed services with the [`de-telstra`](https://github.com/seud0nym/tch-gui-unhide/tree/master/utilities#de-telstra) script.<br>Run `sh de-telstra -?` to see available options, or for some sensible settings, just execute: `sh de-telstra -A`
1. Optionally, download any [extra feature scripts](https://github.com/seud0nym/tch-gui-unhide/tree/master/extras) you want to install into the same directory as the scripts.<br>(*IMPORTANT: Make sure you have installed all pre-requisites as well*)
1. Optionally create your *ipv4-DNS-Servers* and/or *ipv6-DNS-Servers* files in the same directory as the scripts. (See [Optionally Configure Additional DNS Servers](https://github.com/seud0nym/tch-gui-unhide/wiki/Before-Installing#dns))
1. Apply the GUI changes.<br>Run `sh tch-gui-unhide -?` to see available options, or just execute: `sh tch-gui-unhide`
1. Optionally run `sh tch-gui-unhide-cards` to change card sequence and visibility (card visibility can also be changed from the `Management` card)
