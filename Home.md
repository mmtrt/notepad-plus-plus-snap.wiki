## Install

`snap install notepad-plus-plus`

## After Install Run Below Command

`snap connect notepad-plus-plus:process-control`


## Fixes

KDE Plasma has issues for wine apps pinned on taskmanager.

1. Edit file with your fav editor with root access.
 `/etc/xdg/taskmanagerrulesrc`

1. Change
 `ManualOnly=Wine`

1. To
 `#ManualOnly=Wine`

1. Save
 logout then login

## Issues