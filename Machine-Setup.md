**Author:** Chris Miller

Overview

This section serves as a guide on how to set up a virtual machine with Linux and begin the process of establishing the software needed to run the Load.In application.

**1. Initial setup**

   
**1.1 Install VM & Ubuntu**

1. Install VMware to begin the process of establishing a virtual machine with the Linux operating system.

2. Install Ubuntu 20.04.1 LTS as the default operating system for the virtual machine. This is done by selecting the virtual machine that has been created in VMWare and selecting Ubuntu as the operating system. Then by placing the iso file as the boot drive the system will install Ubuntu Linux as the default  operating system.

**1.2 Install Docker & Docker Compose**

1. Update the apt package index, and install the latest version of Docker Engine and containerd, or go to the next step to install a specific version:

```
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```
  2. Install a specific version using the version string from the second column:

```
sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io
```

3. We need to have the updated ver of docker-compose. Run this command:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.28.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && sudo chmod +x /usr/local/bin/docker-compose
```

**1.3 Install Java SDK**
1. Install the Java SDK from the Linux terminal using the following command.
```
sudo apt-get install default-jdk
```



| [User Manual](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/User-Manual) | [Back to Home](https://git-community.cs.odu.edu/baquilin/load.in/-/wikis/Home) |

