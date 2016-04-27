Welcome to the thedeployer wiki!
# Limitations
This only works in a Debian based environment but it's not hard to adapt the script to work in other distros.

# Installation
## Local server
> apt-get -y install **parallel fping**

## Remote server
Copy the content of the local folder **server/** inside of (/opt/vmcreator/) to all of your machines you will be use to running kvm.

# Main components
* **deploy.sh:** Perform a deploy based on the file located in: cfg/deploy.cfg
* **lsvm.sh:** List the state of the machines in the environment.
* **vm.sh:** Perform actions related with the state of vm's... start,stop, etc...

## Background
* **autoname.sh:** Generate a funny name for your machine.
* **clustate.sh:** Connect with all machines in your environment to gather the status of the vm's.
* **ip.sh:** Choose an ip address for your machine.

# Basic usage
## Configure a deploy
> edit **config/deploy.cfg**

### Configure hosts
> edit **host.cfg**

### Setting ip's
> edit **config/ip.cfg**

Due to limitations this is only valid for Debian based systems.

### Perform a deploy

# Workflow