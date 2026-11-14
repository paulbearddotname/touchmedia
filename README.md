# Touch Media

`touchmedia` sets the modification time of photos and videos named `YYYY-MM-DD *.EXT` to the date in their name.

## Install

    sudo install touchmedia /usr/local/bin/

## Help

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
