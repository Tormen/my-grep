# my-grep

BSD grep -- grep's options, each with grep's meaning -- that also searches
the words of PDFs, of Word, Excel, PowerPoint and LibreOffice files, and of
the files in a zip.

    my-grep -n needle x.pdf y.txt      # y.txt:5:needle in text
                                       # x.pdf:P2.L2:needle here
    my-grep -rn Miete .                # ./kosten.ods:P2.L14:Miete ...
                                       # ./steuer.zip/brief.pdf:P2.L3:Miete ...

- **Needs:**
  - BSD grep 2.6 as the `grep` on PATH, as on macOS. GNU grep is not
    supported: it reads some of BSD grep's options differently (`-Z`) and
    lacks others;
  - python3, 3.9 or later (stdlib only), started through `env -S` (macOS;
    coreutils 8.30 or later elsewhere);
  - `pdftotext` on PATH. It is part of poppler (`brew install poppler`);
  - macOS for Word files, .rtf, .odt, .xls and .ppt (its own `textutil` and
    `mdimport`). Elsewhere such a file is reported as one without a text.
- **Install:** copy the one file `my-grep` into a directory on your PATH.
  Then, once, as root, make your state directory, which holds the cache:
  `install -d -m 700 -o <user> /var/db/<user>` (to let a group read the
  cached text: `-m 750 -g <group>`; on a site whose site file moves
  `DATA_BASE_DIR`: `<DATA_BASE_DIR>/<user>`). Without it only a search that
  meets a document fails, with ERROR 00010, which prints this command with your
  names in it.
- **Transparent.** Every option of BSD grep means what it means to grep,
  and one it does not have is refused, never guessed. With no FILE (and no
  `-r`), grep reads stdin unchanged. The exceptions are `-0`, `-V` and
  `--help`, under "Own options".
- **Documents.** What a file is read as, its ending says, in any case (the
  list is in `--help`); nothing looks at its content. One among the files
  grep would search is searched in its text instead, so its lines appear
  like a text file's. They come after the other files' results. With `-n`, a
  line is numbered `P<page, sheet or slide>.L<line on it>`; a Word file, an
  .xls and a .ppt are one page. `-b` counts the bytes of the text, not of
  the document. The form feed pdftotext ends a page with is not part of that
  text: to `^`, `$`, `-x` and `-b` a page's first line is a line like any
  other. pdftotext ends each page's text with an empty line, which is part
  of it: `-c ''` and `-v` count it, and `^$` matches it as the page's last
  line. To `-z` the text is one line.
- **Tables.** A row is a line, a tab between two cells, empty cells left
  out. Excel keeps a date as a number, so it is found as that number; in a
  LibreOffice table it is found as shown.
- **A zip** is searched in the names of the files in it (`P0`) and in the
  words of those that are a document or a text file. Such a line is named
  after both, `steuer.zip/brief.pdf`, also where grep names no file, unless
  `-h`; `-l`, `-L` and `-c` name the zip, a path that exists. By name only: a
  zip in a zip, a file in it that is locked, damaged or over 50 MB, and what
  comes after the first 1000 MB (said). Nothing is unpacked beside it: a file
  is unpacked into a private temp folder while it is read.
- **The cache.** The text is kept in
  `<DATA_BASE_DIR>/<user>/my-grep/text/`: one entry (the text and its page
  map) per real path, mtime, size and way of reading, in the mode of the state
  directory above it (700 gives 700 and 600, 750 gives 750 and 640). Nothing is written beside a document. A changed
  document gets a new entry and its old one goes; another pdftotext, or a
  my-grep that reads better, reads each once more. Eight are read at a time.
  - A document without a text (damaged, locked by a password, a file named
    `.pdf` that is none) is reported on stderr (unless `-s`) and makes the
    exit status 2, as a file grep cannot read does (so not under `-q` with a
    match). A marker that holds the why stops it from being retried until it
    changes; a reader that is missing or was stopped leaves none.
  - Nothing expires by itself: `my-grep --cleanup 90d` says how many cached
    texts and markers have not been used for 90 days (units d, w, m = 30
    days, y) and what a killed run left: page maps without a text that are
    as old, and temp files older than an hour; with `--verbose` it lists
    them. `my-grep --cleanup 90d go` removes exactly those.
    `--cleanup` is a command: the first word, after `--verbose` or
    `--debug` only.
- **For another program:** `my-grep --texts` gives the texts of the files
  named on stdin, kept ones at once, for a program that searches them its own
  way. Its form is in `--help`.
- **Own options.**
  - `--verbose`: each grep command and the documents' counts, on stderr.
  - `--debug`: adds how the arguments were read and each cache entry.
    (`-D` stays grep's `--devices`.)
  - `-0`: `--null`, as in `xargs -0`. grep's own `-0`, a context of 0
    lines, is `-C 0` here.
  - `-V` / `--version`: my-grep's version, build id and the way it reads
    documents, then grep's. While that line stays the same, a document
    unchanged has the same text: my-docs keeps the texts by it.
  - `--help`: my-grep's usage, not grep's. An option that is refused is
    refused first.
- **The site.** `DATA_BASE_DIR` (the cache) and `LOG_BASE_DIR` (the
  trace of an unexpected error, in `<LOG_BASE_DIR>/<user>/`, or in the temp
  directory where that folder does not exist) are `/var/db` and `/var/log`.
  Only a site file moves them: `/LINKS/default/site.conf`, plain
  `KEY="value"` lines and `#` comments, read and never run, so a line
  holding `$` or a backquote is an error (ERROR 00009), as is a site file
  that is there but unreadable (ERROR 00008). It is read only when the
  cache is needed -- a search that meets a document, `--texts`, `--cleanup` -- so these
  errors show only then. It is for a site that has that path: on
  macOS a folder at the root, such as `/LINKS`, is made through
  `/etc/synthetic.conf` (`man synthetic.conf`) and a restart.
- **Tests:** `my-grep --run-tests [<filter>]` (TAP), a command like
  `--cleanup`, as a user other than root; they need `/bin/dash`. For a tree without documents, a list of command
  lines (`t_transparent`) is compared with plain grep: same stdout, same
  exit status.
- **Licence:** GPL-3.0-or-later (`LICENSE`).
