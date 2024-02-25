[ Languages: [English](README.md) ]

Dependencies

* "Arch Linux Distro"

| Dependencies| Description |
| ------ | ------ |
| yay |  Yet another yogurt. Pacman wrapper and AUR helper written in go. (Non-optional) |
| git |  The fast distributed version control system (Non-optional) |
| wget |  Network utility to retrieve files from the Web (Non-optional) |

And some commands in automatic way to do its job i hope you like my tool.

## Preview
[![Hentai-1.png](https://i.postimg.cc/0Qh7SSgZ/Hentai-1.png)]
[![Hentai-2.png](https://i.postimg.cc/R0Dtrt09/Hentai-2.png)]
[![Hentai-3.png](https://i.postimg.cc/HnQ87P9s/Hentai-3.png)]

### Features

GIVE ME A TAARGET

* "Text Editors"
* "FTP / Torrent Apps"
* "Download Managers"
* "Network Conection Apps"
* "VPN clients"
* "Full Stack Tools"
* "Image Editors"
* "Multimedia Apps"
* "Audio Applications"
* "Browsers And Plugins"
* "Office Apps"
* "System Tools Apps"
* "Black Arch Tools"
* "Utilities"
* "Other Apps"


* and more, comming soon...

## Here is how to make the script works

# Install

* Copy zarch.zip to Desktop .
* Open The Terminal .
* Type the following commands :

```
    - [X] cd Desktop
    - [X] unzip zarch.zip
    - [X] cd zarch
    - [X] chmod +x strap.sh
    - [X] chmod +x zarch.sh
    - [X] ./zarch.sh  or  bash zarch.sh
```

# Issues will be fixed asap. Pull Request Welcomed
https://github.com/callmezatiel/zarch/issues

## Buy me a coffee
<a href="https://www.paypal.me/zatiel"><img src="https://img.shields.io/badge/don-paypal-blue"></a> <a href="https://www.patreon.com/zatiel"><img src="https://img.shields.io/badge/don-patreon-ff69b4">


-------------

# Carga script

#!/bin/bash

# Variables
# Regular Colors
Black='\e[0;30m'        # Black
Red='\e[0;31m'          # Red
Green='\e[0;32m'        # Green
Yellow='\e[0;33m'       # Yellow
Blue='\e[0;34m'         # Blue
Purple='\e[0;35m'       # Purple
Cyan='\e[0;36m'         # Cyan
White='\e[0;37m'        # White

# Bold
BBlack='\e[1;30m'       # Black
BRed='\e[1;31m'         # Red
BGreen='\e[1;32m'       # Green
BYellow='\e[1;33m'      # Yellow
BBlue='\e[1;34m'        # Blue
BPurple='\e[1;35m'      # Purple
BCyan='\e[1;36m'        # Cyan
BWhite='\e[1;37m'       # White

# Default
DefaultColor='\e[39m'   # Default foreground color

b='\033[1m'
u='\033[4m'
bl='\E[30m'
r='\E[31m'
g='\E[32m'
y='\E[33m'
bu='\E[34m'
m='\E[35m'
c='\E[36m'
w='\E[37m'
endc='\E[0m'
enda='\033[0m'
spath="$( cd "$( dirname $0 )" && pwd )"
######################################1ST PART###################################################




## 2 

# Zarch Logo
function showlogo {
  clear
echo ""
sleep 0.1
echo -e $Cyan   "    +${Yellow}-------------------------------------------------------------------${Cyan}+"
sleep 0.1
echo -e $Yellow   "    |                                                                  $Yellow |"
sleep 0.1
echo -e "     |$Red             ███████╗ █████╗ ██████╗  ██████╗██╗  ██╗             $Yellow |"
sleep 0.1
echo -e "     |$Red             ╚══███╔╝██╔══██╗██╔══██╗██╔════╝██║  ██║             $Yellow |"   
sleep 0.1
echo -e "     |$BRed               ███╔╝ ███████║██████╔╝██║     ███████║             $Yellow |"  
sleep 0.1
echo -e "     |$BRed              ███╔╝  ██╔══██║██╔══██╗██║     ██╔══██║             $Yellow |" 
sleep 0.1
echo -e "     |$Red             ███████╗██║  ██║██║  ██║╚██████╗██║  ██║             $Yellow |" 
sleep 0.1
echo -e "     |$Red             ╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝             $Yellow |"  
sleep 0.1
echo -e "     |$Red              \e[1;37m  Buy Me A Coffe: patreon.com/zatiel                $Yellow |"
sleep 0.1
echo -e $Cyan   "    +${Yellow}-------------------------------------------------------------------${Cyan}+${Yellow}"
sleep 0.1
echo -e "               \e[101m\e[1;37m::    Follow me on: twitter.com/CallMeZatiel   ::\e[0m\n"
echo -e "           \e[101m\e[1;37m| [!]  | The Ultimate Script For Arch Linux | Ver.1.0  |\e[0m\n"               
}
#}}}



## Menu

