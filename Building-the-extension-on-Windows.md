This guide has been tested in the following environment:

* Operating system: Windows 11 Pro, version 25H2
* CPU architecture: x64
* CLI: Command Prompt or PowerShell

## Preparing the Environment

The build dependencies can be installed with winget, follow
[this](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
guide to set it up. Alternatively, download and install
the listed dependencies from their official sources.

Open the console as the current user, install
Git and Node.js with winget.

```shell
winget install -e -s winget --id Git.Git
winget install -e -s winget --id OpenJS.NodeJS.LTS --version 24.16.0
```

Close and reopen the console as the current user,
check the installed build dependencies.

```shell
git --version && node --version
```

## Building the Extension

The build process consists of cloning the repository,
installing the dependencies, and building the extension.

Open the console as the current user,
build the extension for the intended browser.

```shell
# clone repository (replace <version>)
git clone --depth 1 --branch v<version> https://github.com/dessant/youtube-video-quality.git
cd youtube-video-quality

# install dependencies
npm ci

# build for Chrome
npm run build:prod:zip:chrome

# build for Edge
npm run build:prod:zip:edge

# build for Firefox
npm run build:prod:zip:firefox
```

The extension will be in the `artifacts\<browser>` folder.
