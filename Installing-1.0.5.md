# Installing 1.0.5

This release adds:

- Companion toggle to show/hide air quality (AQI) in the weather widget (default: shown)
- AQI colors updated to specified EPA ranges (already applied)

## Steps

1. cd ~/WallCalToDo
1. `git pull origin main`
1. git fetch --tags
1. git checkout v1.0.5
1. ./pi-setup/install.sh                # landscape (default)
1. ./pi-setup/install.sh --rotate 90    # portrait mount
