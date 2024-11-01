## Contents

1. [Windows](https://github.com/obsproject/obs-plugintemplate/wiki/Build-System-Requirements#windows)
2. [macOS](https://github.com/obsproject/obs-plugintemplate/wiki/Build-System-Requirements#macos)
3. [Ubuntu/Linux](https://github.com/obsproject/obs-plugintemplate/wiki/Build-System-Requirements#ubuntu)

## Supported Build Platforms

Development of OBS Studio plugins has the same requirements as development of OBS Studio itself: A current version of the platform's preferred development platform and a current version of the platform itself are required.

### At A Glance

| Platform  | Tool   |
|-----------|--------|
| Windows   | Visal Studio 17 2022 |
| macOS     | XCode 16.0 |
| Windows, macOS  | CMake 3.30.5 |
| Ubuntu 24.04 | CMake 3.28.3 |
| Ubuntu 24.04 | `ninja-build` |
| Ubuntu 24.04 | `pkg-config`
| Ubuntu 24.04 | `build-essential` |

### Windows

Development on Windows requires use of _Visual Studio 17 2022_ and the Windows Platform SDK version _10.0.22621_. This also means that **at least Windows 10 or Windows Server 2016 are required for development**. Refer to the [official system requirements](https://learn.microsoft.com/en-us/visualstudio/releases/2022/system-requirements) to check if your chosen platform is supported.

Visual Studio can be installed with built-in CMake support, which makes a separate installation of CMake optional on Windows. If a separate installation of CMake is desired, we suggest developers install the most recent official version of it.

### macOS

Development on macOS requires use of _Xcode 16_, which itself requires at least _macOS 14.5+_ to run. Note that Xcode updates at the half-way point between macOS versions will usually drop support for the _prior_ version of macOS, so using macOS 15 is highly suggested.

The easiest way to install CMake on macOS is to use [Homebrew](https://brew.sh), which can also be used to install all other tools and utilities a developer might want to have available at their disposal. Follow the installation instructions on their website to set up Brew on your machine and then simply install CMake via `brew install cmake`. Homebrew by default only supports the most recent official release of software, which is also the suggested version to use.

### Ubuntu

Out of the box OBS Studio provides support for Ubuntu _24.04_ and Flatpak. As such the plugin template also only provides documentation and support for these environments.

There are no barriers to compile, package, or distribute a plugin for other distributions, but due to the rich landscape of Linux distributions, they (and their at times differing requirements) cannot be documented here.

At the very least building a plugin on a Linux (or Linux-like) platform thus requires that the distribution provides CMake at version 3.28 or more recent. To support CMake in discovering required system packages, having the appropriate variant of `pkg-config` installed is also beneficial.

Linux developers can use any build system [supported by CMake's build generator](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html), though the most common variants are either Unix Makefiles or Ninja. Ensure that the desired build system is also installed on the build machine.