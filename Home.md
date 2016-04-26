Welcome to the thedeployer wiki!
# Limitations
This only works in a Debian based environment but it's not hard to adapt the script to work in other S.O

# Installation

> apt-get -y install **parallel fping**

# Main components
* deploy.sh
* lsvm.sh
* vm.sh

## Background
* autoname.sh
* clustate.sh
* ip.sh

# Basic usage
## Configure a deploy
> edit **config/deploy.cfg**

### Configure hosts
> edit **host.cfg**

### Setting ip's
> edit **config/ip.cfg**

Due to limitations this is only valid for Debian based systems.

### Perform a deploy