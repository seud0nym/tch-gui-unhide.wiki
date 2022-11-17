Before commencing the installation of tch-gui-unide, you must have [acquired root access](https://github.com/seud0nym/tch-gui-unhide/wiki/Acquire-Root-Access) and have SSH access to your device with a tool such as [PuTTY](https://putty.org/).

1. [Before Installing](https://github.com/seud0nym/tch-gui-unhide/wiki/Before-Installing)
1. [Installing](https://github.com/seud0nym/tch-gui-unhide/wiki/Installing)
1. [After Installing](https://github.com/seud0nym/tch-gui-unhide/wiki/After-Installing)

## TL;DR
*Skip any of these steps that you have already done.*
1. Acquire [root](https://github.com/seud0nym/tch-gui-unhide/wiki/Acquire-Root-Access) access on your device, and ensure it is running a supported firmware version.
1. Insert a USB stick and ensure it is the current directory by executing:<br>`cd /mnt/usb/USB-A1/` (your mount directory *may* differ).
1. Get the latest release for your firmware by executing:<br>`curl -skL https://raw.githubusercontent.com/seud0nym/tch-gui-unhide/master/get | sh -s --`
    - There are [optional parameters](https://github.com/seud0nym/tch-gui-unhide/wiki/Before-Installing#get) you can add after `--` to control how the `get` behaves.
1. If the `get` script reports that your bank plan is not optimal, run:<br>`./set-optimal-bank-plan`<br>(*WARNING: This will reboot your device*)
1. Harden root access and disable un-needed services with the [`de-telstra`](https://github.com/seud0nym/tch-gui-unhide/tree/master/utilities#de-telstra) script.<br>Run `./de-telstra -?` to see available options, or for some sensible settings, just execute: `./de-telstra -A`
1. Optionally, download any [extra feature scripts](https://github.com/seud0nym/tch-gui-unhide/tree/master/extras) you want to install into the same directory as the scripts.<br>(*IMPORTANT: Make sure you have installed all pre-requisites as well*)
1. Optionally create your *ipv4-DNS-Servers* and/or *ipv6-DNS-Servers* files in the same directory as the scripts. (See [Optionally Configure Additional DNS Servers](https://github.com/seud0nym/tch-gui-unhide/wiki/Before-Installing#dns))
1. Apply the GUI changes.<br>Run `./tch-gui-unhide -?` to see available options, or just execute: `./tch-gui-unhide`
1. Optionally run `./tch-gui-unhide-cards` to change card sequence and visibility
