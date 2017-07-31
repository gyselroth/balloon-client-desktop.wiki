# Automation
All builds are triggered automatically with commits into master. Windows builds are handled by [Appvoyer](https://ci.appveyor.com/project/raffis/balloon-client-desktop) whereas OSX and Linux builds are handled by [Travis-ci](https://travis-ci.org/gyselroth/balloon-client-desktop).

# Manually
Of course you can also building manually besides our CI tools.

## Linux
**Requirements**
* nodejs LTS v6.x
* libsecret-1-dev

**Build only**\
`npm run build-linux`

**Build and draft release to github**\
`npm run release-linux`

## OSX
**Requirements**
* XCode

**Build only**\
`npm run build-osx`

**Build and draft release to github**\
`npm run release-osx`

## Windows
**Requirements**
* Microsoft Visual Studio 2015
* npm install -g windows-build-tools

If you do not want to sign your build you can also leave out CSC_LINK and CSC_LINK.

**Build only**\
`CSC_LINK=/path/to/p12/cert CSC_KEY_PASSWORD=p12_key_password npm run build-win`

**Build and draft release to github**\
`CSC_LINK=/path/to/p12/cert CSC_KEY_PASSWORD=p12_key_password npm run release-win`

# Release
npm run release-* automatically drafts releases to github. See balloon desktop client [releases](https://github.com/gyselroth/balloon-client-desktop/releases).