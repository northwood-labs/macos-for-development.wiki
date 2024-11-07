> [!TIP]
> **Initial setup:** 1. [[ Updating macOS ]] • 2. [[ Determining your shell ]] • 3. [[ Installing the Xcode CLI Tools ]] • 4. [[ Installing Homebrew ]]

**Xcode** is a development tool for building apps for Apple’s platforms. It tends to be an extremely large download.

The **Xcode CLI Tools** are a _much smaller download_ and provides the core CLI tools that are leveraged for all other development on the Mac platform.

## :star: Recommended approach

<div><img src="images/xcode-cli@2x.png" alt="Xcode icon" width="55"></div>

Use the `xcode-select` command to install the CLI tools. This will open a dialog box prompting you to begin the installation process.

```bash
xcode-select --install
```

If you receive the following message…

> xcode-select: note: Command line tools are already installed. Use "Software Update" in System Settings or the softwareupdate command line interface to install updates

…this means that the Xcode CLI tools are already installed.

## Alternative approach

See [[ Installing Xcode | Xcode ]].
