# Installing 1.0.6

This release adds:

- Moved "Show sunrise/sunset" toggle to right-aligned row with other display toggles
- Styled "Show air quality" toggle to match other display toggles

## Steps

1. `cd ~/WallCalToDo`
1. `git pull origin main`
1. `git fetch --tags`
1. `git checkout v1.0.6`
1. `./pi-setup/install.sh`                # landscape (default)
1. `./pi-setup/install.sh --rotate 90`    # portrait mount
