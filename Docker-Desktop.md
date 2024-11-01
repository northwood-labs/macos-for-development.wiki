## Overview

**Docker** is a tool for leveraging containerized environments, making it easy to run/test software or host local development environments.

Docker leverages a feature of the Linux kernel, and therefore does not run natively on macOS (or Windows). [Docker Desktop](https://docker.com/desktop) is a desktop application and set of CLI tools that enable you to interact with containers. Docker Desktop installs a very small Linux environment and binds its virtualization to macOS using [HyperKit](https://github.com/moby/hyperkit) and [Hypervisor.framework](https://developer.apple.com/documentation/hypervisor).

> [!IMPORTANT]
> Again, **Docker does not run natively on macOS.** Docker Desktop is not just the desktop application — it's _any_ use of the `docker` CLI tool used directly in a macOS terminal.

## Installation with [[ Homebrew | Installing Homebrew ]]

The following command will install the complete [Docker Desktop](https://docker.com/desktop) package, including all CLI tools. Docker Desktop will then self-update.

```bash
brew install --cask docker
```

### Recommended settings

Settings not listed here, set them however you want.

| Settings Tab         | Setting                                                          | Value                      |
|----------------------|------------------------------------------------------------------|----------------------------|
| General              | Use containerd for pulling and storing images                    | ✓                          |
|                      | Use Virtualization framework                                     | ✓                          |
|                      | Choose file sharing implementation for your containers           | VirtioFS                   |
|                      | Use Rosetta for x86_64/amd64 emulation on Apple Silicon          | ✓                          |
| Resources → Advanced | Enable Resource Saver                                            | ✓                          |
| Software updates     | Automatically check for updates                                  | ✓                          |
|                      | Always download updates                                          | ✓                          |
| Extensions           | Enable Docker Extensions                                         | ✓                          |
|                      | Allow only extensions distributed through the Docker Marketplace | ✓                          |
| Advanced             | Choose how to configure the installation of Docker's CLI tools   | System (requires password) |
|                      | Allow the default Docker socket to be used (requires password)   | ✓                          |

## Alternatives

If you don't want to use Docker Desktop, then you can run a Linux VM with Docker installed there.

* [Colima](https://github.com/abiosoft/colima)
* [Lima](https://lima-vm.io)
* [Parallels Desktop](https://www.parallels.com) (can automate with [Vagrant](https://www.vagrantup.com))
* [VMWare Fusion](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware+Fusion) (can automate with [Vagrant](https://www.vagrantup.com) + [VMWare Provider](https://github.com/hashicorp/vagrant-vmware-desktop))
* [VirtualBox](https://www.virtualbox.org) (can automate with [Vagrant](https://www.vagrantup.com))
* [UTM](https://mac.getutm.app)
