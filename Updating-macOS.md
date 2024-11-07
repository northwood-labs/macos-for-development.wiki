> [!TIP]
> **Initial setup:** 1. [[ Updating macOS ]] • 2. [[ Determining your shell ]] • 3. [[ Installing the Xcode CLI Tools ]] • 4. [[ Installing Homebrew ]]

**macOS** is the name of the operating system which runs on Mac computers. Before it was called _macOS_, it was called **OS X** (2011–2016), and before that, it was called **Mac OS X** (2000–2011).

The current release is **macOS 15 “Sequoia”**.

## Checking your macOS version

1. Open your terminal by searching for it in _Spotlight_.

    <div><img src="images/terminal@2x.png" alt="Terminal icon" width="55"></div>

1. Run the `sw_vers` command.

    ```bash
    $ sw_vers
    ProductName:		macOS
    ProductVersion:		15.2
    BuildVersion:		24C5057p
    ```

    This is the output of **my** command; yours may be different. If there is a _letter_ at the end of `BuildVersion`, it means you're running a _Developer Beta_ or _Public Beta_.

1. Alternatively, you can use the user interface.

    1. In the upper left-hand corner is the Apple menu ().
    1.  → _About This Mac_

        <div><img src="images/about-this-mac@2x.png" alt="Terminal icon" width="25%"></div>

## Installing updates

1. Open your terminal by searching for it in _Spotlight_.

    <div><img src="images/terminal@2x.png" alt="Terminal icon" width="55"></div>

1. Run the `softwareupdate` command to see if there are any macOS updates to install.

    ```bash
    $ softwareupdate -l -i -a
    Software Update Tool

    Finding available software
    No updates are available.
    ```

1. Alternatively, you can use the user interface.

    1. In the upper left-hand corner is the Apple menu ().
    1.  → _System Settings…_
    1. Once _System Settings_ is open, navigate to _General_ → _Software Update_.
    1. Install the updates which are available.
