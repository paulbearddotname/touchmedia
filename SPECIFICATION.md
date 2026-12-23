# touchmedia Specification

This document specifies what `touchmedia` does, and the qualities its design relies on.
It describes behaviour, not how any particular version is written.

## Purpose

`touchmedia` makes the modification time of photos and videos agree with the date in their file name.
It is for media whose names were set to the date they were taken, but whose modification times were lost when they were copied, edited or restored.

## Terms

- **Source**: a file or directory given on the command line.
- **Media file**: a regular file whose name matches the media name pattern.
- **Name date**: the date `YYYY-MM-DD` at the start of a media file's name.
- **File date**: the calendar date of a file's current modification time, in local time.

## Media name pattern

A file name matches when all of these hold, ignoring case:

- It starts with `YYYY-MM-DD`, where each `Y`, `M` and `D` is a digit.
- That is followed by a space, then any text, which may be empty.
- It ends in one of these extensions: `.mp4`, `.mov`, `.mpg`, `.360`, `.jpg`, `.jpeg`, `.png`, `.heic`.

Only the file's own name is matched, not the directories above it.
Directories whose names match are ignored.

## Invocation

| Option | Effect |
| --- | --- |
| `-h` | Print the usage text to standard error and exit successfully. |
| `-d` | Dry run: report the changes without making them. |
| `SRC...` | One or more files or directories to search. |

A `SRC` starting with `-` is treated as a relative path, not as an option.

## Usage text

The usage text is exactly this, where `<version>` is the tool's version, as `X.Y.Z`.
Wherever the tool's name follows `Usage:`, or starts an example's command, it is the name the script was run as, without its directory.

```text
touchmedia version <version>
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

## Validation

Validation happens before anything is changed.
Each failure prints a message to standard error and exits with a non-zero status.

| Condition | Message |
| --- | --- |
| Unknown option, no `SRC`, or an empty `SRC` | the usage text |
| A `SRC` that does not exist | `<SRC> not found` |
| No supported way to list files is available | `No supported find or stat found` |

A `SRC` that is a symbolic link to something missing does not exist.

## Behaviour

### Search

- Each source is searched recursively.
  A source that is a file is considered on its own.
- Symbolic links are not followed, including a source that is a symbolic link.
- Only regular files are considered.

### Decision

For each media file:

1. The name date is read from the name.
2. The file date is read from the current modification time.
3. If they are the same date, the file is left alone, and nothing is reported.
   The time of day is not compared, so a photo taken at 14:30 keeps its time.
4. Otherwise the modification time is set to 00:00:00 local time on the name date.
   With `-d`, nothing is changed.

Each change is reported before it is made, so one that fails is still reported.

Only the modification time changes.
The access time, content, name and other attributes are left alone.
A file is never created.

### Output

Each file that is changed, or would be with `-d`, is reported to standard output as three lines:

```text
PATH
    OLD
    NEW
```

- `PATH`: the file's path, as reached from the source given.
- `OLD`: the current modification time, as `YYYYMMDDhhmm.ss` in local time.
- `NEW`: the new modification time, as `YYYYMMDD0000.00`.

Files are reported in the order the search finds them, which is not sorted.
Each change is reported before it is made, so one that fails is still reported.

### Exit status

- Zero when every source was searched and every change made.
- Non-zero when validation failed, a directory could not be read, or a change could not be made.
  Processing stops at the first change that fails.

## Non-functional requirements

### Streaming

- The search and the changes run concurrently: each media file is decided and changed as soon as it is found, without first collecting the full list.
- Memory use does not depend on the number of files.

### Performance

- Each file costs one metadata read, and a change only when the dates differ.
- File content is never read.
- A faster listing strategy is used when the system offers one, with a slower, portable fallback that finds the same files.

### Idempotence

- Running twice makes no further changes: after the first run, every media file's file date matches its name date.
- `-d` reports exactly what a real run would change, and changes nothing.

### Portability

- Runs on Linux and macOS, and other Unix-like systems with equivalent tools.
- All dates and times are in the local time zone.

## Limitations

- File names that contain a newline are not supported.
- The name date is not checked for validity.
  A name such as `2020-13-45 x.jpg` is reported, and with no `-d` the run stops when the change fails.
- A file reachable from two sources, or twice through one, is considered once each time it is found.
- The extension list is fixed.
