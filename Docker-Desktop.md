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

## Alternatives

If you don't want to use Docker Desktop, alternate approaches to running Docker (e.g., [Lima](https://lima-vm.io), [Colima](https://github.com/abiosoft/colima)) also include a very small Linux environment that binds to macOS resources, but they tend to be a little more heavyweight. Other solutions involve running a full Linux VM using tools like [Parallels Desktop](https://www.parallels.com), [VMWare Fusion](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware+Fusion), [VirtualBox](https://www.virtualbox.org), or [UTM](https://mac.getutm.app) — possibly automated using tools like [Vagrant](https://www.vagrantup.com) (with [VMWare Provider](https://github.com/hashicorp/vagrant-vmware-desktop) if needed).
