# How to add apps to ``pi-ware``.
To add an app to ``pi-ware``, you need to have 3 core files,

## 1. ``description.txt``
   -Containing the app's description,
   -a website(can be the GitHub repo),
   -And the app author(you).
## 2. ``install`` (no extension)
   -If your app installs any dependencies add the following line to your script,
  ```
   export PW_PREFIX="$HOME/.local/share/pi-ware"
   PACMANG="$(cat $PW_PREFIX/inst-pref)"
  ```
   and to install a package run,
  ```
   sudo $PACKMANG packagename
  ```

## 3. ``uninstall`` (no extension)
   -As stated before, if your app installs any dependencies you have to add the following line to your script,
  ```
    export PW_PREFIX="$HOME/.local/share/pi-ware"
    PACMANG="$(cat $PW_PREFIX/inst-pref)"
  ```
   then to uninstall a package run,
  ```
   sudo $PACKMANG packagename
  ```


***
Previus: [Pi-Ware wiki homepage](https://github.com/zachthecoder14/pi-ware/wiki)

Next: [Add an app to Pi-Ware (Tutorial)](https://github.com/zachthecoder14/pi-ware/wiki/Add-apps-to-pi-ware.-(Tutorial))