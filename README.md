# my-grep

BSD grep -- grep's options, each with grep's meaning -- that also searches
PDFs.

    my-grep -n needle x.pdf y.txt      # y.txt:5:needle in text
                                       # x.pdf:P2.L2:needle here

- **Needs:**
  - BSD grep 2.6 as the `grep` on PATH, as on macOS. GNU grep is not
    supported: it reads some of BSD grep's options differently (`-Z`) and
    lacks others;
  - python3, 3.9 or later (stdlib only), started through `env -S` (macOS;
    coreutils 8.30 or later elsewhere);
  - `pdftotext` on PATH. It is part of poppler (`brew install poppler`).
- **Install:** copy the one file `my-grep` into a directory on your PATH.
  Then, once, as root, make your state directory, which holds the cache:
  `install -d -m 700 -o <user> /var/db/<user>` (to let a group read the
  cached text: `-m 750 -g <group>`; on a site whose site file moves
  `DATA_BASE_DIR`: `<DATA_BASE_DIR>/<user>`). Without it only a search that
  meets a PDF fails, with ERROR 00010, which prints this command with your
  names in it.
- **Transparent.** Every option of BSD grep means what it means to grep,
  and one it does not have is refused, never guessed. With no FILE (and no
  `-r`), grep reads stdin unchanged. The exceptions are `-0`, `-V` and
  `--help`, under "Own options".
- **PDFs.** A PDF is a file whose name ends in `.pdf`, in any case; nothing
  looks at its content. One among the files grep would search is searched
  in its text instead, so its lines appear like a text file's. They come
  after the other files' results. With `-n`, a PDF line is numbered
  `P<page>.L<line on that page>`. `-b` counts the bytes of the extracted
  text, not of the PDF. The form feed pdftotext ends a page with is not
  part of that text: to `^`, `$`, `-x` and `-b` a page's first line is a
  line like any other. pdftotext ends each page's text with an empty line,
  which is part of it: `-c ''` and `-v` count it, and `^$` matches it as
  the page's last line. To `-z` the text is one line.
- **The cache.** The text comes from pdftotext and is kept in
  `<DATA_BASE_DIR>/<user>/my-grep/text/`: one entry (the text and its page
  map) per PDF real path, mtime and size, in the mode of the state
  directory above it (700 gives 700 and 600, 750 gives 750 and 640). Nothing is written beside a PDF. A changed
  PDF gets a new entry and its old one goes.
  - A PDF pdftotext cannot read (a file named `.pdf` that is none, too) is
    reported on stderr (unless `-s`) and makes the exit status 2, as a
    file grep cannot read does (so not under `-q` with a match). A marker
    stops it from being retried until it changes.
  - Nothing expires by itself: `my-grep --cleanup 90d` says how many cached
    texts and markers have not been used for 90 days (units d, w, m = 30
    days, y) and what a killed run left: page maps without a text that are
    as old, and temp files older than an hour; with `--verbose` it lists
    them. `my-grep --cleanup 90d go` removes exactly those.
    `--cleanup` is a command: the first word, after `--verbose` or
    `--debug` only.
- **Own options.**
  - `--verbose`: each grep command and the PDF counts, on stderr.
  - `--debug`: adds how the arguments were read and each cache entry.
    (`-D` stays grep's `--devices`.)
  - `-0`: `--null`, as in `xargs -0`. grep's own `-0`, a context of 0
    lines, is `-C 0` here.
  - `-V` / `--version`: my-grep's version and build id, then grep's.
  - `--help`: my-grep's usage, not grep's. An option that is refused is
    refused first.
- **The site.** `DATA_BASE_DIR` (the cache) and `LOG_BASE_DIR` (the
  trace of an unexpected error, in `<LOG_BASE_DIR>/<user>/`, or in the temp
  directory where that folder does not exist) are `/var/db` and `/var/log`.
  Only a site file moves them: `/LINKS/default/site.conf`, plain
  `KEY="value"` lines and `#` comments, read and never run, so a line
  holding `$` or a backquote is an error (ERROR 00009), as is a site file
  that is there but unreadable (ERROR 00008). It is read only when the
  cache is needed -- a search that meets a PDF, `--cleanup` -- so these
  errors show only then. It is for a site that has that path: on
  macOS a folder at the root, such as `/LINKS`, is made through
  `/etc/synthetic.conf` (`man synthetic.conf`) and a restart.
- **Tests:** `my-grep --run-tests [<filter>]` (TAP), a command like
  `--cleanup`, as a user other than root; they need `/bin/dash`. For a tree without PDFs, a list of command
  lines (`t_transparent`) is compared with plain grep: same stdout, same
  exit status.
- **Licence:** GPL-3.0-or-later (`LICENSE`).
