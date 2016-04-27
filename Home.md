Welcome to the thedeployer wiki!


# Limitations
* This only works in a Debian based environment but it's not hard to adapt the script to work in other distros.
* The vm is attached (by default) to br100 (public) and br200 (private) so you have ensure this two interfaces are created before to perform a deploy.


# Installation
## Local server
> apt-get -y install **parallel fping**

## Remote server
* Copy the content of the local folder **server/** inside of (/opt/vmcreator/) to all of your machines you will be use to running kvm guesses.
* Plus, you will need to install the packages in order to create the vm from the scripts:

> apt-get -y install **virt-builder virt-install**

# Main components
* **deploy.sh:** Perform a deploy based on the file located in: **cfg/deploy.cfg**
* **lsvm.sh:** List the state of the guesses in the environment.
* **vm.sh:** Perform actions related with the state of vm's... start,stop, etc...

## Background
* **autoname.sh:** Generate a funny name for your machine just in case you don't provide one.
* **clustate.sh:** Connect with all machines in your environment to gather the status of the vm's.
* **ip.sh:** Choose an ip address for your machine.
* **wrap.sh:** It's used to create the vm in the remote host.
* **sync-profiles.sh:** Sync local resource profiles with remote (but not viceversa) to create machines based on those preferences.

# Basic usage

## Create resource profiles
Create a file inside of: **server/profiles/**, with **.profile** extension. The name must be the name of the profile. PE: **name.profile**

The file should have this format:

* VCPU=2
* RAM=4096
* DISK=4G
* NET_PUB=1
* NET_PRIV=1

## Configure a deploy
> edit **config/deploy.cfg**

You have the possibility to create vm's using two methods:
### One by one
> hostname=host01:profile=small:ip=12.12.12.12

> hostname=host02:profile=small:ip=13.13.13.13

Where:
* hostname: is the name given to the vm.
* profile: is the profile file previously created.
* ip: whatever free ip present in your **cfg/ip.cfg** file.

### Automatically
This is useful if you need to create a high density of vm's without specify hostname and ip. P.E:
> profile=medium:number=50

Specifying **distrib** you force the script to deploy the vm's in a specific host. P.E
> profile=small:number=10:distrib=blade1


### Configure hosts
> edit **host.cfg**

The hosts you will be use to run your vm's. The format for the file is: `hostname:ip:zone` (notice the separators **":"**)


### Setting ip's
> edit **config/ip.cfg**

And insert all ip's you want to use to your infrastructure.
The format of the file is:
`ip:netmask:broadcast:gateway` (notice the separators **":"**)

### Perform a deploy
Just run:
> ./deploy.sh 

or
> ./deploy.sh cfg/deployfile.cfg

# Workflow