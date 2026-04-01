# Organix — Terminal File Organizer

A simple, fast, interactive terminal file organizer written in C. Cleans messy directories (like `~/Downloads`) by grouping files into folders based on type.

## Features

- **Interactive TUI** — Preview before committing changes
- **Smart Grouping** — Categorizes by extension (Images, Documents, Videos, Audio, Archives, Others)
- **Undo Support** — Reverse any organization with `--undo`
- **Dry Run Mode** — Preview without moving files
- **Cross-Platform** — Linux, macOS, Windows (MinGW)
- **Zero Dependencies** — Standard C only (optional ncurses for enhanced UI)

## File Categories

| Extensions | Folder |
|---|---|
| jpg, jpeg, png, gif, bmp, svg, webp, ico, tiff | Images |
| pdf, doc, docx, txt, odt, xls, xlsx, ppt, pptx, csv, rtf | Documents |
| mp4, mkv, avi, mov, wmv, flv, webm | Videos |
| mp3, wav, flac, aac, ogg, wma, m4a | Audio |
| zip, tar, gz, rar, 7z, bz2, xz, tgz | Archives |
| Everything else | Others |

## Building

### Basic (no ncurses — works everywhere)

```bash
make
```

### With ncurses TUI (Linux/macOS)

```bash
make ncurses
```

> Requires `libncurses-dev` (Debian/Ubuntu) or `ncurses` (Homebrew on macOS).

### Windows (MinGW)

```bash
gcc -Wall -std=c99 -I. -o organix.exe main.c scanner.c organizer.c ui.c undo.c utils.c
```

## Usage

### Organize interactively

```bash
./organix ~/Downloads
```

Press **Enter** to confirm, **Q** to quit, **D** for dry run (ncurses mode).

### Dry run (preview only)

```bash
./organix --dry-run ~/Downloads
```

### Undo last organization

```bash
./organix --undo ~/Downloads
```

## Example

```
$ ./organix ~/Downloads

========================================
  ORGANIX - Terminal File Organizer
========================================

  Directory: /home/user/Downloads
  ---------------------------------

  Images/ (3 files)
      - photo1.jpg
      - screenshot.png
      - wallpaper.webp

  Documents/ (2 files)
      - resume.pdf
      - notes.txt

  Videos/ (1 files)
      - tutorial.mp4

  Total: 6 files in 3 groups

  [Enter] Organize   [Q] Quit
```

After Enter:

```
Organizing files...
Done! 6 files organized into 3 folders.
Run './organix --undo /home/user/Downloads' to undo.
```

## Project Structure

```
organix/
├── main.c          # Entry point, CLI parsing
├── scanner.c       # Directory scanning (POSIX + Windows)
├── organizer.c     # File grouping and moving
├── ui.c            # TUI (ncurses + fallback)
├── undo.c          # Undo log save/restore
├── utils.c         # Path and string utilities
├── include/
│   └── organix.h   # Shared types and declarations
├── Makefile
└── README.md
```

## How Undo Works

A `.organix_undo_log` file is saved in the target directory:

```
/home/user/Downloads/photo.jpg -> /home/user/Downloads/Images/photo.jpg
```

`--undo` reads and reverses each move, then deletes the log.

## License

MIT
