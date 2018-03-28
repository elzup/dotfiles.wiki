# Directory Structure

```
~/Brewfile/
~/dotfiles/
~/Dropbox/
```

# Setup on macOS

### Brewfile

```sh
curl -sL https://raw.githubusercontent.com/elzup/Brewfile/master/install.sh | sh
```

### dotfiles

```sh
cd
git clone git@github.com:elzup/dotfiles.git
./dotfiles/scripts/install_mac.sh
```

### ghq

```sh
go get github.com/motemen/ghq
```

### .ssh

* DropBox Setup
* 1Password Setup

```sh
cp ~/Dropbox/.ssh.zip ~/
unzip ~/.ssh.zip         # need 1Pass
```




## Editors

IntelliJ

```
File > Setting Repositry > https://github.com/elzup/IntelliJ.conf
```

RubyMine

```
File > Setting Repositry > https://github.com/elzup/RubyMine.conf
```

Atom setting-sync

```
apm install sync-settings
GITHUB_TOKEN={1pass} GIST_ID={1pass} atom
Sync Setting: Restore
```
