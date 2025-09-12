> :information_source: Updated to BFDS 7.0.x

This wiki page describes how to set up your BFDS installation.

 * [Requirements](#requirements)
 * [Install from a file](#install-from-a-file)
 * [Upgrade from a file](#upgrade-from-a-file)
 * [Install a *development* version](#install-a-development-version)

## Requirements

First, take a look at the [Release notes](Release-notes) page to get the *required* software versions for:
 * the [Blender application](https://www.blender.org/) hosting the BFDS add-on, other versions may not work;
 * the target [NIST FDS](https://pages.nist.gov/fds-smv/) solver, other versions may fail to read the exported cases.

Then, install the required version of [Blender](https://www.blender.org/) on your computer,
as explained in the relevant [Blender documentation](https://docs.blender.org/manual/en/latest/getting_started/install/index.html).

Being so specific in scope, the BFDS add-on is [not yet](https://extensions.blender.org/approval-queue/bfds/) distributed as an official Blender add-on. To begin using it, you need to download, install, and enable the latest released version, as described in the following paragraphs.

> BFDS could one day be included into the [Blender Extensions](https://extensions.blender.org/) portal,
> the online directory of free and Open Source extensions for Blender.
> The approval process is [currently ongoing](https://extensions.blender.org/approval-queue/bfds/). 

## Install from a file

### Step 1: Download the add-on package

Go to the the [release page](https://github.com/firetools/bfds/releases)
and download the most recent `bfds-x.x.x.zip` package on the right side of the page.

> Do not unzip the package yourself, Blender installs directly from the zipped package.

### Step 2: Install the add-on

1. Start Blender.
1. Select the `Edit > Preferences` menu, and go to the `Add-ons` section in the left sidebar.
1. At the top-right of the `Add-ons` section, click the `v` button and select `Install from Disk`.
1. In the file browser, navigate to the location where you saved the `bfds-x.x.x.zip` package.
1. Select the package and click `Install Add-on`.

> After installation, Blender will list the add-on as `BFDS fire simulations`.

### Step 3: Enable the add-on

1. In the same `Add-ons` section, enable the BFDS add-on by checking the box next to it.

> You should now see BFDS panels available in Blender.
> If the add-on does not activate, check the console window for any errors that may have occurred.
> In this case, please file an issue on the [issue tracker](https://github.com/firetools/bfds/issues).

![](p/prefs-addons-bf-enable.png)

### Step 4: Post-install setup

1. In the same `Add-ons` section, click the `>` button to expand the BFDS preferences panel.
1. Click on the `Load Default BFDS Settings` button to complete the setup. The default BFDS startup file is loaded, and the external commands for your platform updated. 
1. When you’re done configuring, click `Save Preferences` button at the bottom left of the `Preferences` window.

> This ensures your BFDS setup will persist the next time you start Blender.

![](p/prefs-addons-bf-postinstall.png)

## Upgrade from a file

Use the same procedure as [installing](#install-from-a-file).

> Do not forget the post-install setup step,
> if you want to enjoy the updated BFDS default settings.
> But this may cancel some of your customizations.

## Install and upgrade a *development* version

If you want to stay on the edge of development to test brand new features,
instead of installing a stable release, you can clone
the [`firetools/bfds` repository](https://github.com/firetools/bfds) on your computer.

Then link the `bfds/source` folder to your local Blender add-ons folder.
The linked folder should be renamed from `source` to `bfds`.

Blender has a built-in shortcut to jump straight into the local add-ons folder. Here’s how:
1. In Blender, select the `Edit > Preferences` menu, and go to the `Add-ons` section in the left sidebar.
1. Find any installed add-on (e.g., BFDS).
1. Expand its entry by clicking on the the `>` button.
1. The `File:` field show the path to the add-ons folder.

> Beware that you need to be Git savvy to install a development version,
> and that version could be unstable.

