# cmm (clear-my-mac)

Switch off the macOS defaults nobody asked for: animations, hijacked shortcuts,
text substitutions, intrusive UI, stray Dock icons.

One Python file, no dependencies (uses the system `/usr/bin/python3`). Every
setting is backed up to `~/.config/cmm/backup.json` before it is written, so any
tweak can be reverted to exactly what you had.

## Usage

```sh
./cmm                                  # interactive checklist
./cmm status                           # what is currently switched off
./cmm apply --recommended --dry-run    # show the commands without running them
./cmm apply key-lookup text-autocorrect
./cmm revert key-lookup
./cmm revert --all
./cmm finder-reset                     # reset per-folder Finder views
```

In the checklist a ticked box means "switched off". Untick a box and press Enter
to restore the previous value.

## What it covers

- **Animations**: windows, Dock, Mission Control, Launchpad, Finder, Quick Look, Reduce Motion.
- **Shortcuts**: dictation, Look Up (⌃⌘D), Help (⇧⌘/), man page services (⇧⌘A, ⇧⌘M),
  Quick Note, VoiceOver, the input source popup.
- **Text input**: autocorrect, auto-capitalization, smart quotes and dashes, inline predictions.
- **UI and Finder**: edge tiling, click-wallpaper-to-reveal-desktop, Dock recents,
  screenshot thumbnail, file extensions, `.DS_Store` on external drives, one view for all folders.
- **Dock**: remove individual Apple app icons.
- **Instant swipe between desktops** (optional): builds
  [InstantSpaceSwitcher](https://github.com/jurplel/InstantSpaceSwitcher) from source at a
  pinned commit and enables its trackpad swipe override. Needs `git`, `swift`
  (`xcode-select --install`) and Accessibility access.

## Notes

- Written and tested on macOS 15 (Sequoia). Other versions may ignore some keys.
- Reduce Motion lives in a protected domain: the terminal needs Full Disk Access,
  or turn it on in System Settings → Accessibility → Display.
- Some settings only take effect after the app restarts or after logging out and in.
- System apps cannot be deleted (they live on the sealed system volume); cmm only removes their Dock icons.
