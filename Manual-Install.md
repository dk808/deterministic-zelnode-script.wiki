# WIP/UNDER CONSTRUCTION
# Deterministic Zelnode and Zelflux Manual Install Guide

## Requirements
* Collateral (10K Basic/ 25K Super/ 100K BAMF) [Exchange List](https://www.coingecko.com/en/coins/zelcash#markets)
* Control wallet and will recommend to use [Zelcore](https://zel.network/project/zelcore/download.html)
* SSH client such as [MobaXterm](https://mobaxterm.mobatek.net/download.html) or [Putty](https://www.putty.org/)
* VPS that meets the required specs for the tier
  * BAMF | 8vCore | 32GB RAM | 600GB SSD | 6TB total monthly bandwidth @ 100mbps+
  * Super | 4vCore | 8GB RAM | 150GB SSD | 4TB total monthly bandwidth @ 100mbps+
  * Basic | 2vCore | 4GB RAM | 50GB SSD | 2.5TB total monthly bandwidth @ 100mbps+

## Initial Setup
**1. Login as root, copy password you got from your VPS provider, and right click and paste. You won't see password being typed out but it's there so hit enter after pasting. Create a user, add user to the sudo group, install docker from their apt repo, add user to the docker group, and reboot. List of commands to do all this.**
  * **adduser USERNAME** _Change USERNAME to name of your choice and replace USERNAME with one you chose in following commands._
  * **adduser USERNAME sudo**
  * **sudo apt-get update**
  * **sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common -y**
  * **curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**
  * **sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"**
  * **sudo apt-get update**
  * **sudo apt-get install docker-ce docker-ce-cli containerd.io -y**
  * **adduser USERNAME docker**
  * **reboot**

_**Note: You will be prompted to add user info after you create a password. Just leave them blank and hit enter it is not required.**_

![initial](https://user-images.githubusercontent.com/41762330/78452503-62746080-7640-11ea-84fb-36da4feb86a3.gif)

**2.  Sign back in as the User you just created and update and upgrade packages and install required dependencies for zelcash.**
  * **sudo apt-get update && sudo apt-get upgrade -y**
  * **sudo apt-get install build-essential pkg-config libc6-dev m4 g++-multilib autoconf libtool ncurses-dev unzip git python python-zmq zlib1g-dev wget curl bsdmainutils automake -y**

![initial1](https://user-images.githubusercontent.com/41762330/78458638-d37b3e80-7667-11ea-9387-081095479c73.gif)

**3.  Create the Zelcash directory, Zelcash conf file, and bootstrap(optional but do recommend it for quick sync).**
  * **mkdir ~/.zelcash**
  * **touch ~/.zelcash/zelcash.conf**
  * **cat << EOF > ~/.zelcash/zelcash.conf**\
**rpcuser=USERNAME**\
**rpcpassword=PASSWORD**\
**rpcallowip=127.0.0.1**\
**rpcallowip=172.18.0.1**\
**rpcport=16124**\
**port=16125**\
**zelnode=1**\
**zelnodeprivkey=YOUR_ZELNODE_PK**\
**zelnodeoutpoint=YOUR_COLLATERAL_TXID**\
**zelnodeindex=TX_OUTPUT_INDEX**\
**server=1**\
**daemon=1**\
**txindex=1**\
**listen=1**\
**externalip=SERVER_IP_ADDR**\
**bind=SERVER_IP_ADDR**\
**addnode=explorer.zel.cash**\
**addnode=explorer2.zel.cash**\
**addnode=explorer.zel.zelcore.io**\
**addnode=blockbook.zel.network**\
**maxconnections=256**\
**EOF**

_**Note: Change rpcuser, rpcpassword, zelnodeprivkey, zelnodeoutpoint, zelnodeindex, externalip, and bind with your values. Best way to do this is copy this to a text editor such as notepad, replace values, then copy and paste it to the terminal.**_

**Optional Bootstrap to Sync Quick**
  * **wget https://www.dropbox.com/s/ioxzqainqojenor/zel-bootstrap.zip; unzip zel-bootstrap.zip -d ~/.zelcash; rm zel-bootstrap.zip** 

![initial2](https://user-images.githubusercontent.com/41762330/78462893-9a54c580-768b-11ea-9999-a502a11bd846.gif)

