# Version History

## In-Progress

- Initial scoreboard implementation ([#7](https://github.com/davisdude/slp2mp4/issues/7))
- Added `--help-most` and `--help-all`

## 4.0.1

- Fixed invalid zip file logging

## 4.0.0

- Totally reworked all internals
- Improved file output options:
    - Removed `prepend_directory` option
    - Added "video name template" option (only available if `context.json` exists)
- Removed concept of different modes
- Optionally exclude sets marked for stream (via `context.json`)
- Combine videos for easier upload ([#50](https://github.com/davisdude/slp2mp4/issues/50))
- Added `monitor` option to continuously scan for input files ([#20](https://github.com/davisdude/slp2mp4/issues/20))
- Auto-generate CLI / GUI config menus ([#33](https://github.com/davisdude/slp2mp4/issues/33))
- Allow users to configure temp dir more easily ([#23](https://github.com/davisdude/slp2mp4/issues/23))
- Testing! ([#8](https://github.com/davisdude/slp2mp4/issues/8))
- Options to override anti-aliasing settings ([#51](https://github.com/davisdude/slp2mp4/issues/51))
- Custom gecko codes ([#54](https://github.com/davisdude/slp2mp4/issues/54))
- Fixed renders under load stopping as soon as "GAME!" appeared
- Fixed ffmpeg invocation errors caused by PyInstaller

## 3.1.1

- Changed the replacement chars for "." and "/" to "․" and  "⧸", respectively
- Only save non-default configs from the GUI ([#35](https://github.com/davisdude/slp2mp4/issues/35))
- Skip rendering partial framedumps on stop
- Handle sigint in CLI + clean up temp files on stop ([#36](https://github.com/davisdude/slp2mp4/issues/36))
- Improved logging and error handling ([#38](https://github.com/davisdude/slp2mp4/issues/38))
    - Made tkinter not required for headless runs ([#44](https://github.com/davisdude/slp2mp4/pull/44) - thanks to @DaltonSW for contributing!)
- Fix handling of foreign character filenames on Windows ([#47](https://github.com/davisdude/slp2mp4/pull/47) - thanks to Vlerk for reporting!)

## 3.1.0

- Add build that bundles ffmpeg with the install (thanks to @ianwal for contributing!)
- Simplified `runtime.name_replacements` implementation
- The "Stop" button in the GUI now actually works :)
- Added quotes / apostrophes to the default replacement list
- Allow changing gecko codes via the config
- Fixed "File owned by another process" issue on windows that happened during high load
- Fixed issue where `stdin` would get messed up when run from CLI

## 3.0.7

- Various improvements around output name handling:
    - Added `runtime.name_replacements` to allow users to have arbitrary
      replacements for title names.
    - Fixed handling of titles with periods before the file extension.
    - Use ` ` instead of `_` for path joining.
    - In single mode, only consider files ending with `.slp`.
    - In zip mode, handle nested zip files better.
- Fixed bug preventing usage of directory mode
- Ensure that config paths that are expected to be files are actually files
- Added `runtime.preserve_directory_structure`

## 3.0.6

- Fixed directory and zip names getting messed up in GUI mode

## 3.0.5

- Fixed dolphin not respecting resolution settings on Windows
- Fixed `double` and `zip` modes improperly truncating paths with `.` in their
  names
- Renamed `replay_manager` mode to `zip` mode
- Improved display of mode names / descriptions in GUI
- Fixed config parsing edge cases

## 3.0.4

- Fixed `~` not being validated properly in config paths
- Use proper dolphin backend names
- Handle invalid TOML files more gracefully
- Fixed `resolution` dropdown in GUI

## 3.0.3

- Fixed a bug where `replay_manager` sometimes wouldn't work properly on
  Windows due to very long path names
- Improved output file name handling
- Changed `volume` to be an ffmpeg setting, since Dolphin framedump ignores
  volume settings apparently
- Only sanitize output filename, not whole directory
- Allow using more than 1 process per CPU

## 3.0.2

- Works on Windows again (how silly of me to assume `os.sched_getaffinity` would
  be multiplatform).

## 3.0.1

- Allow `replay_manager` to accept directories or `.zip` files.

## 3.0.0

- Totally reworked. Run modes:
    - `single`
    - `directory`
    - `replay_manager`
- Added a GUI
- Settings for volume, file output configuration, and more

## Prior

Ancient history.
