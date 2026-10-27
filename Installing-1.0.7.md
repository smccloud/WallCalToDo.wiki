# Installing 1.0.7

This release fixes:

- Google Calendar events now update on the wall when two Google accounts are configured, even when the same event appears on both accounts.
- Edits that leave an event's start time unchanged (renaming, extending, recoloring, or changing its location) now reach the display instead of waiting for some unrelated event to move.

## Steps

1. `cd ~/WallCalToDo`
1. `git pull origin main`
1. `git fetch --tags`
1. `git checkout v1.0.7`
1. `./pi-setup/install.sh`                # landscape (default)
1. `./pi-setup/install.sh --rotate 90`    # portrait mount
