# CLI Music Player

A simple CLI-based music player made in C++.

This program scans the whole `D:` drive and finds `.wav` and `.flac` music files, then allows playing them from the terminal.

Currently supported:

* `.wav`
* `.flac`

## Note

I haven't studied queues, stacks, and other data structures yet, so this project uses simple linear search.

The program also does not store indexed files. Every time the `.exe` file is opened, it scans the whole `D:` drive again to find music files.
