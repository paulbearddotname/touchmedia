# Touch Media

`touchmedia` sets the modification time of photos and videos named `YYYY-MM-DD *.EXT` to the date in their name.

Files whose modification time is already on that date are left alone.
Others are set to midnight at the start of that date.
The extensions are `.mp4`, `.mov`, `.mpg`, `.360`, `.jpg`, `.jpeg`, `.png` and `.heic`, in any case.

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- Optionally, GNU `find` (`gfind`), for faster file listing

## Install

Install the tool, and its man page:

```bash
sudo install touchmedia /usr/local/bin/
sudo install -d /usr/local/share/man/man1/
sudo install -m 644 touchmedia.1 /usr/local/share/man/man1/
```

Then `man touchmedia` shows the manual.

## Help

```text
$ touchmedia -h
touchmedia version 1.0.0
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

## Test

```bash
./test
```

The tests run `./lint` and then the tests on this machine, and again in a Debian container when Podman, Docker or the macOS `container` tool is running.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
