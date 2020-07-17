## notepad-plus-plus Snap

## Install

_Note: After installing this snap it is mandatory to connect plugs without connecting these snap will not work_

**Stable**

`snap install notepad-plus-plus`

**Optional Plugs**

`sudo snap connect notepad-plus-plus:removable-media`

## Fixes

**font rendering in kde.**

1. Open plasma settings

1. Open fonts 

1. Change use anti-aliasing to `enabled` from `default`

1. Open configure

1. Change Sub-pixel rendering type to `RGB` from `System default`

1. Change Hinting style to `Slight` from `System default`

1. Apply then run the snap app

## Issues

**Foreign characters e.g. chinese not displayed correctly**

1. Download font of your choice from these links.

1. code2000 (http://www.alanwood.net/downloads/) or the gnu unicodefont (http://unifoundry.com/unifont/index.html)

1. Paste font here `$HOME/snap/notepad-plus-plus/common/.wine/drive_c/windows/fonts`

1. Set font in npp setting.

1. Rerun npp.