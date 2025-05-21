# How to use with your dotfiles

This Wiki only applies to this original repo, if you try to use it as a guide with another fork you will probably encounter issues.

**It's always recommended to make a manual backup of your dotfiles.**

> [!IMPORTANT]
> The path **~/Developer/mac-setup** is expected by the script; it's used to generate symlinks and relative path operations. If you want to use a different directory, you need to change the variable ROOT_DIR inside main.sh as well to reflect the change.

1. Clone and delete my dotfiles.

```sh
git clone https://github.com/jaycedam/mac-setup.git ~/Developer/mac-setup
rm -rf ~/Developer/mac-setup/dotfiles/*
```

2. Back up your dotfiles and Brew packages. This moves your dotfiles to the project directory, then creates symlinks back to $HOME. This way allows you to manage all your configs with git and it's easier to sync to a remote repo. It will also back up your Brew packages into a Brewfile (you need to have Brew installed):

```sh
bash ~/Developer/mac-setup/main.sh
```

Then select the option to update the backup.

Now [add your remote repository](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories#adding-a-remote-repository).

Then you can commit your changes and sync to your remote repo.

> [!TIP]
> If you install new Brew packages, just repeat the step 2 above to update your backup.


