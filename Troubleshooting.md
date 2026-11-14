# Troubleshooting

## The restart did not work
1. Open **Settings** and switch the restart mode to **Detached**.
2. Still failing? Send these files on Discord and tell us your launcher:
   - `logs/downloadmod-restart.log`
   - `logs/downloadmod-child-output.log`

## My update is not active
The old file is probably still in use. Close or restart Minecraft and it
will be swapped automatically.

## The Shaders tab is missing
Install **Iris**. The tab only appears when it is present.

## "Mod settings" button does nothing
Install **Mod Menu**.

## Nothing shows up in search
- Check your internet connection.
- Results only include projects that support Minecraft 1.21.11
  (and Fabric, for mods).

## A download failed
The file is deleted if its SHA-512 hash is missing or does not match.
This protects you from corrupted files. Try again.

## Data pack not working
Type `/reload` in the world (needs cheats or operator rights),
or reopen the world.