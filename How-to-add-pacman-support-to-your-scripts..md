# Adding pacman support to your scripts

## Step 1:

Copy the following code:
```
export PW_PREFIX="$HOME/.local/share/pi-ware"
PACMANG="$(cat $PW_PREFIX/inst-pref)"
```
Place this after ``#!/bin/bash``, like this:
```
#!/bin/bash

export PW_PREFIX="$HOME/.local/share/pi-ware"
PACMANG="$(cat $PW_PREFIX/inst-pref)"
```

## Step 2:

Then run the command like this:
```
sudo $PACKMANG 'install' 'packagename'
```
Or, if you want to uninstall a package run:
```
sudo $PACKMANG 'uninstall' 'packagename'
```

# That's all folks!

That's it! You have successfully added pacman support to your scripts!

If you ever have problems you can contact us on [![Pi-Ware Discord server](https://img.shields.io/discord/840124418528378881?color=7289da&label=Discord%20Server&logo=discord&style=flat-square)](https://discord.gg/BU8F6D8X6s), or by creating an issue [here](https://github.com/zachthecoder14/pi-ware/issues/new/choose).