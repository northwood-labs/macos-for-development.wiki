**Xcode** is a development tool for building apps for Apple’s platforms. It tends to be an extremely large download.

The **Xcode CLI Tools** are a _much smaller download_ and provides the core CLI tools that are leveraged for all other development on the Mac platform.

## Installing the Xcode CLI Tools

### :star: Recommended approach

<div><img src="images/xcode-cli@2x.png" alt="Xcode icon" width="55"></div>

Use the `xcode-select` command to install the CLI tools. This will open a dialog box prompting you to begin the installation process.

```bash
xcode-select --install
```

If you receive the following message…

> xcode-select: note: Command line tools are already installed. Use "Software Update" in System Settings or the softwareupdate command line interface to install updates

…this means that the Xcode CLI tools are already installed.

### Alternative approach

<div><img src="images/xcode@2x.png" alt="Xcode icon" width="55"></div>

Alternatively, you can [install the entire Xcode from the App Store](https://apps.apple.com/us/app/xcode/id497799835?mt=12) (U.S. link).

After it installs, launch Xcode and accept any agreements. You can review the location by running the `xcode-select -p` command.

```bash
$ xcode-select -p
/Applications/Xcode.app/Contents/Developer
```
