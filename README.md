# ppa
ppa install repository, Gambas Shell gsh, em6502

# Note Release of Version 7.1.2
This release fixes most bugs and requires gbs3 3.21 or greater

# Note new directory 3.18 supports 3.18.4 and below
3.18 directory now supports the older byte code versions
appimage in all cases is 3.18.4
Archlinux version is 3.18.4 until arch updates to 3.19

# Update for new Releases of Debian/mint/ubuntu
```
sudo -i
curl -s --compressed "https://justlostintime.github.io/ppa/ubuntu/KEY.gpg" | gpg --dearmor > /etc/apt/trusted.gpg.d/westwood-archive-key.gpg
sudo curl -s --compressed -o /etc/apt/sources.list.d/gsh.list "https://justlostintime.github.io/ppa/ubuntu/gsh.list"
sudo apt update
```

# Add Additional application source
```
curl -s --compressed "https://justlostintime.github.io/ppa/ubuntu/KEY.gpg" | sudo apt-key add -
sudo curl -s --compressed -o /etc/apt/sources.list.d/gsh.list "https://justlostintime.github.io/ppa/ubuntu/gsh.list"
sudo apt update
```

# Install software
```
sudo apt install gsh
or
sudo apt install em6502
```

# Note for Linux Mint 27
Mint 27 checks passwords in a new way (polkit 127). The gsh desktop supports it from gsh-desktop 0.1.8.33 on; an older
one keeps asking for the password in the Update Manager. Upgrade it once in a terminal:
```
sudo apt update && sudo apt install gsh gsh-desktop
```
