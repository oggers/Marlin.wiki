Welcome to the Marlin wiki!

## In order to clone the Marlin MyPrusai3:

`$ git clone git@github.com:oggers/Marlin.git`

`$ git checkout MyPrusai3`

## To update local repository:

`$ git pull`

## To update Marlin MyPrusai3 (i.e. configuration.h):

`$ git add Configuration.h`

`$ git commit -m "<message>"`

`$ git push origin MyPrusai3` 

## [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)

`$ git fetch upstream`

`$ git checkout Development`

`$ git merge upstream/Development`

`$ git push`

## [Configure a remote for a fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)

To check if upstream is configured:

`$ git remote -v`

If upstream is not present configure it:

`$ git remote add upstream git@github.com:MarlinFirmware/Marlin.git`

##Delete a branch

`$ git branch -D MyPrusai3`

`$ git push origin --delete MyPrusai3`

##Create a branch

`$ git checkout -b MyPrusai3`
