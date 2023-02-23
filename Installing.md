To apply tch-gui-unhide to your system, simply execute the script:
```
./tch-gui-unhide <options>
```

The script accepts the following options:
- -a 4|5
    - Set the number of cards across on screen width greater than 1200px
    - The default is the current setting, or *-a4* for first time installs.
- -b y|n
    - Enable (*-by*) or Disable (*-bn*) background updating of dashboard cards.
    - The default is the current setting, or *-by* for first time installs.
- -t l|n|c|t|m
    - Set a light (*-tl*), night (*-tn*), classic(*-tc*) or default Telstra Classic (*-tt*) or Telstra Modern (*-tm*) theme
    - The default is the current setting, or Telstra Classic if no theme has been applied
- -c b|o|g|p|r|m|M
    - Set the theme highlight colour: 
        - *-cb*=blue 
        - *-co*=orange 
        - *-cg*=green 
        - *-cp*=purple 
        - *-cr*=red 
        - *-cm*=monochrome 
        - *-cM*=monochrome (with monochrome charts)
    - The default is the current setting, or *-cm* for the light theme or *-cb* for the night theme
- -i y|n
    - Show (*-iy*) or hide (*-in*) the card icons.
    - The default is the current setting, or *-in* for the light theme and *-iy* for the night theme
- -C n|s|i
    - Keep or remove chart cards: *-Cn*=No Chart Cards will be available *-Cs*=Only the Summary Chart Card will be available *-Ci*=Only the Individual Chart Cards will be available
    - The default is the current setting, or *-Ci* if no theme has been applied
- -h d|s|n|"text"
    - Set the browser tabs title to VARIANT (*-hd*), VARIANT-MAC_ADDRESS (*-hs*), HOSTNAME (*-hn*) or (*-h"text"*) the specified "text".
    - Default is the current setting
- -d y|n
    - Enable (*-dy*) or Disable (*-dn*) the default user (i.e. no login required to access the Web interface)
    - The default is the current setting
- -f y|n
    - Enable (*-fy*) or Disable (*-fn*) Firmware upgrade in the web GUI
    - The default is the current setting
- -l y|n
    - Keep the Telstra landing page (*-ly*) or de-brand the landing page (*-ln*) (applicable to Smart Modem Gen 2 and later only)
    - The default is current setting, or *-ln* if no theme has been applied
- -p y|n
    - Use decrypted text field (*-py*) or masked password field (*-pn*) for SIP Profile passwords
    - The default is current setting (i.e. *-pn* by default)
- -s a|b
    - Configure the start page after login: *-sa*=Advanced Dashboard or *-sb*=Basic Home Page (ignored if stock GUI only has Advanced mode)
    - The default is current setting
- -v y|p|n
    - Enable (*-vy*) check for new stable releases and show 'Update Available' button in GUI, or Disable (*-vn*)
    - Use *-vp* to check for both stable and pre-releases 
    - The default is current setting or *-vy* for first time installs
- -m y|n
    - Minify (*-my*) GUI Lua code (*EXPERIMENTAL!!*)
    - The default is current setting or *-mn* for first time installs
- -L
    - Do NOT apply a custom logo if found. 
    - Normally, if there is a logo.gif file found in one of: the current directory, /root, or the USB drive, or in a "logo" (case-insensitive) directory in one of those places, it will overwrite the logo in *all* themes.
- -T
    - Apply the theme settings *ONLY*. All other processing is bypassed.
- -x *feature*
    - Download the specified **tch-gui-unhide-xtra.*feature*** script.
    - Specify *-x feature* multiple times to download multiple scripts.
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
