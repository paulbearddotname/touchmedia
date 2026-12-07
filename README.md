# Touch Media

`touchmedia` sets the modification time of photos and videos named `YYYY-MM-DD *.EXT` to the date in their name.

Files whose modification time is already on that date are left alone.
Others are set to midnight at the start of that date.
The extensions are `.mp4`, `.mov`, `.mpg`, `.360`, `.jpg`, `.jpeg`, `.png` and `.heic`, in any case.

![touchmedia: set the modification time of photos and videos to the date in their name](touchmedia.svg)

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- Optionally, GNU `find` (`gfind`), for faster file listing

## Install

Install the tool, and its man page:

```bash
sudo make install
```

Then `man touchmedia` shows the manual.
To install somewhere other than `/usr/local`, set `PREFIX`: `make install PREFIX="${HOME:?}/.local"`.
To remove the tool and its man page, run `sudo make uninstall`.

## Help

```text
$ touchmedia -h
touchmedia version 1.2.0
Copyright (c) 2026 Paul Beard.
Website: paulbeard.name

touchmedia sets the modification time of photos and videos named YYYY-MM-DD *.EXT to the date in their name.

Usage: touchmedia [-h] [-d] SRC...

Options:
 -h  show this help
 -d  show the changes without making them
 SRC file or directory to search

Examples:
  Show the changes for the Pictures directory
    touchmedia -d ~/Pictures
```

## Limitations

- File names that contain a newline are not supported.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Security

See [SECURITY.md](SECURITY.md) to report a security problem.

## Test

```bash
./test
```

The tests run `./lint` and then the tests on this machine, and again in Debian, Ubuntu, Fedora and Alpine containers when Podman, Docker or the macOS `container` tool is running. In Alpine they run twice: with GNU `find` installed, and with only BusyBox's own commands. Each test also runs with GNU `find` turned off.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
