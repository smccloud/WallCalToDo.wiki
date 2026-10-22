# Installing 1.0.4

This release adds:

- Companion toggle to show/hide sunrise/sunset times in the calendar header (default: shown)
- Updated AQI color mapping to match the specified EPA ranges (0-50 #00e400, 51-100 #ffff00, 101-150 #ff7e00, 151-200 #ff0000, 201-300 #8f3f97, 301+ #7e0023)

## Steps

1. cd ~/WallCalToDo
1. `git pull origin main`
1. git fetch --tags
1. git checkout v1.0.4
1. ./pi-setup/install.sh                # landscape (default)
1. ./pi-setup/install.sh --rotate 90    # portrait mount