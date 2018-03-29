# Directory Structure

```
~/Brewfile/
~/dotfiles/
~/Dropbox/
```

# Setup on macOS

Complex script

```sh
# brew
echo "export PATH=/usr/local:$PATH" >> .bash_profile
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
curl -sL https://raw.githubusercontent.com/elzup/Brewfile/master/install.sh | sh
cd ~/Brewfile
brew bundle
xargs npm install --global < ./npm-global-list

# dotfiles link
curl -sL https://raw.githubusercontent.com/elzup/dotfiles/master/scripts/install_mac.sh | sh

# ghq
go get github.com/motemen/ghq

# zsh plugins
ghq get https://github.com/zsh-users/zsh-completions
ghq get https://github.com/zsh-users/zsh-autosuggestions
ghq get https://github.com/zsh-users/zsh-syntax-highlighting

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
