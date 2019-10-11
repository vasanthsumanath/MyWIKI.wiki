# Issue with MACOS update from Mojave to Catalina

## Post upgrade while executing git command was getting below error

_$ git init_

_xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun_

### Resolution

update Xcode command line tool

_$ xcode-select --install_