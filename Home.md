# MacOS Automated Setup Wiki
Detailed information and FAQ.

## What is being backed up:

* .config folder in your home directory.
* VSCodium settings.json and installed extensions.
* Amethyst plist with user preferences.
* Installed packages by Homebrew, they're saved into a Brewfile.

## How to update the backup to your own:
Just run `bash backup.sh` to update the backup. It will create a backup of everything listed in the previous section. If you're going to modify the list of packages to install, make sure to remove its dependencies on the different script modules.  

I recommend to keep the fish shell package as well as its config folder, since that's where the Homebrew path was added. The brew command will not work on the default zsh unless you add it to a .zprofile file first. (if you do, make sure to add it to the backup.sh)

## Default settings changed:
You can add or remove these changes by editing the preferences.sh module.

* Dock: Position left, autohide, recents disabled
* Finder: Show file extensions, show hidden files, show path bar, list view default, keep folders on top, search scope to current folder.
* Spaces: Disable rearrange Spaces automatically, group by app in mission control.
* Security: Enables firewall.