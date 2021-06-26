# Tutorial:

## We will make a app named ``MyApp``, You can download the example [here](http://oxmc.github.io/pi-ware/files/MyApp-Tutorial.zip).

## Step 1:

Make a folder named ``MyApp``.

## Step 2:

in the folder make 3 files,

``description.txt``

``install``

``uninstall``

The folder tree should look like this:

```
MyApp/
├─ description.txt
├─ install
└─ uninstall
```

If you want to add an icon make sure it is in ``.PNG`` form,

And the dimensions are 35x35,

name it ``icon.png``

Then your directory tree will look like:

```
MyApp/
├─ icon.png
├─ description.txt
├─ install
└─ uninstall
```

## Step 3:

Let's edit the install script's code,

Here's an example install script:

```
#!/bin/bash

#Variables
AppName="MyApp"
AppLocation="Menu > Accessories > $AppName"
RepoUrl="https://example.com/$AppName"
export PW_PREFIX="$HOME/.local/share/pi-ware"
PACMANG="$(cat $PW_PREFIX/inst-pref)"
fwe=""
ers=""

#Functions
function error {
  echo -e "\e[91m$1\e[39m"
  if [ "$2" == "exit" ]; then
    exit 1
  else
    fwe="1"
    ers+="$1"
  fi
}

function warning {
  echo -e "\e[91m$2\e[39m"
  sleep "$1"
}

#Main
echo "Installing $AppName"
#Clone repo
git clone $RepoUrl || error "Unable to clone ${AppName}'s repo!" exit
#Cd into repo
cd $AppName || error "Unable to cd into ${AppName}!"
#Run install script
bash install || error "Unable to run ${AppName}'s install script!"

#Inform user that the install has finished
#Check if finished with errors
if [ "${fwe}" == "1" ]; then
  echo "This script finished with errors, Here are the errors: ${ers}"
  exit 1
elif [ "${fwe}" == "0" ]; then
  echo "Successfully installed $AppName. You can find it in %AppLocation."
  echo "Closing in 5 seconds."
  sleep 5s
  exit 0
fi
```
## Analyzing the script's functions

Notice the ``error`` function?

That function allows you to inform the user when a hence ``error``, accurs.

Also notice when we clone the github repo, the error function has ``exit`` at the end of it?

That tells the script to exit with exit code 1, which means exit error.

# Step 4:

Now we will work on the ``uninstall`` script.

here's a ``uninstall`` script example:

```
#!/bin/bash

#Variables
AppName="MyApp"
RepoUrl="https://example.com/$AppName"
export PW_PREFIX="$HOME/.local/share/pi-ware"
PACMANG="$(cat $PW_PREFIX/inst-pref)"
fwe=""
ers=""

#Functions
function error {
  echo -e "\e[91m$1\e[39m"
  if [ "$2" == "exit" ]; then
    exit 1
  else
    fwe="1"
    ers+="$1"
  fi
}

function warning {
  echo -e "\e[91m$2\e[39m"
  sleep "$1"
}

#Main
warning 5 "Warning: Uninstall $AppName will remove any saved data associated with $AppName. /n To cancel press CTRL + C in the next 5 seconds."
echo "Uninstalling $AppName"
#Remove AppNames's folder
rm -rf ~/$AppName || error "Unable to remove ~/$AppName"

#Inform user that the uninstall has finished
#Check if finished with errors
if [ "${fwe}" == "1" ]; then
  echo "This script finished with errors, Here are the errors: ${ers}"
  exit 1
elif [ "${fwe}" == "0" ]; then
  echo "Successfully uninstalled $AppName."
  echo "Closing in 5 seconds."
  sleep 5s
  exit 0
fi
```
## Analyzing the script's functions

Notice the ``warning`` function?

That allows us to ``warn`` the user about what ever we want for a certain amount of time.

To use it you run: ``warning amountoftime "message"``

# That's all folks!

That's all you need to make an app for pi-ware, but remember to test it.

This page is continued [here](,).