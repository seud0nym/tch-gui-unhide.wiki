When a new release becomes available, an indicator will be shown in the GUI (unless the script was run with the `-vn` option).

There are 3 ways to upgrade to the new release:

1. <a href="#gui">GUI</a>
1. <a href="#automated">Automated</a>
1. <a href="#manual">Manual</a>

<a name="gui"></a>

## Upgrade via the Web User Interface

Click on the `Upgrade Available` button in the GUI when it is visible. You will be shown the changelog of enhancements and fixes since the last update you applied, and the drop-down box at the top of the screen has 3 options:

### Manually Upgrade tch-gui-unhide

Selecting this option will open a new browser window to allow you to download the latest release, which you will then have to manually apply. This option is most useful if you want to apply any new options to your installation.

### Upgrade tch-gui-unhide Now

Use this option to download and apply the upgrade automatically. When you select this option, no further interaction is required until the upgrade completes. All existing configuration options applied when you installed `tch-gui-unhide` will be retained and re-applied.

### Ignore This Update

If you wish to ignore this release, select the **Ignore** option to hide the `Upgrade Available` button until the next release is available. If you wish to *never* be notified of a new release through the GUI, re-run `tch-gui-unhide` with the `-vn` option.

<a name="automated"></a>

## Automated Upgrade (Requires Internet Access on the device)

1. Log on to your device and change to the directory where you copied the last release.
2. Execute: `./tch-gui-unhide -U`
    - You do not need to re-specify the parameters you initially used when installing, as they are persisted with the installation (but you can apply any new or changed options as you require).

<a name="manual"></a>

## Manual Upgrade

A manual upgrade is identical to a new installation, so just follow the instructions on the [Installation](https://github.com/seud0nym/tch-gui-unhide/wiki/Installation#install) page.

You do not need to re-specify the parameters you initially used when installing, as they are persisted with the installation (but you can apply any new or changed options as you require).

<a name="pre"></a>

## Pre-releases

Occasionally, a pre-release will be made available to test a new feature, or to fix an issue affecting a small number of users.

There are two types of pre-releases:

### tch-gui-unhide only

If an update is applied to the `tch-gui-unhide` installation script (or if there is a full pre-release with updated utility scripts but you do not wish to apply the utility script changes), you can download and apply the changes by:

1. Log on to your device and change to the directory where you copied the last release.
2. Execute: `./tch-gui-unhide -u && ./tch-gui-unhide -y`
    - You do not need to re-specify the parameters you initially used when installing, as they are persisted with the installation (but you can apply any new or changed options as you require).

### Full pre-release

Download and apply the latest pre-release archive directly to the device with the following command:
```
 curl -skL https://raw.githubusercontent.com/seud0nym/tch-gui-unhide/master/get | sh -s -- -pg
```
(See [here](https://github.com/seud0nym/tch-gui-unhide/wiki/Before-Installing#get) for all the optional parameters that you can specify on the `get` script.)
