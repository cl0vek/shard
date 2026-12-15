# Shard

Shard reads and writes tar and ZIP archives in Cave. For tar it handles
v7, POSIX ustar, pax and the GNU extensions. For ZIP it handles PKWARE's
format with ZIP64. GNU tar, bsdtar, Info-ZIP, 7-Zip and Python's `tarfile`
and `zipfile` all read what it writes, and it reads what they write.
DEFLATE and CRC-32 come from the [tuff](https://github.com/cl0vek/tuff) quarry. Shard has no
other dependency.

Cave's `fs` module cannot list or create directories, stat a file, change
a mode or set a time. Shard is therefore a format library over bytes and
seekable files:

- the caller supplies member names, modes and times when writing;
- extraction writes regular files into directories that already exist;
- directories, links and devices in an archive are reported, not created.

Every reader treats its input as hostile. A malformed archive gives a
typed `Error`, never a trap or an endless loop. Member names that would
leave the extraction directory can be classified, and the extractors
refuse them. A ZIP archive is checked against zip-bomb limits before any
data is read.

## Using it

Depend on the package and on tuff by their source roots in your
application's `quarry.manifest`:

```
entry:src/main.cave
dep:shard=../shard/src
dep:tuff=../tuff/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`shard::tar_read`). Import
the types you name: `use shard::TarReader`, `use shard::Error`. `match`
arms on an `Error` need no import. Developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### tar in memory

A `TarWriter` appends to an `out` buffer. Each member's header is plain
ustar when every field fits. Otherwise a pax extended header goes first.
`tar_read` lists an archive held in a buffer, and `tar_entry_data`
copies a member's data out of it.

```cave
fn main() -> i32 {
    // Write an archive: every call appends to `out`.
    var w = shard::tar_writer_new()
    var out: bytes = seq_new()
    let a = shard::tar_add_dir(&mut w, &std::bytes_from_str("notes"), &mut out)
    var e = shard::tar_entry(&std::bytes_from_str("notes/todo.txt"))
    e.mtime = 1700000000
    e.mode = 384                                    // 0600
    let text = std::bytes_from_str("buy milk\n")
    let c = shard::tar_add(&mut w, &e, &text, &mut out)
    let f = shard::tar_finish(&mut w, &mut out)
    print(len(out))                                 // 10240

    // Read it back from the buffer.
    match shard::tar_read(&out, &shard::tar_limits()) {
        Ok(archive) => {
            for i in 0..len(archive.entries) {
                let m = &archive.entries[i]
                print(&m.name)                      // notes/, then notes/todo.txt
            }
            let i = shard::tar_find(&archive, &std::bytes_from_str("notes/todo.txt"))
            var data: bytes = seq_new()
            let got = shard::tar_entry_data(&archive, i, &out, &mut data)
            print(&data)                            // buy milk
            print(archive.entries[i].mode)          // 384
        }
        Err(err) => { return 1 }
    }
    return 0
}
```

The output does not depend on anything but the entries, so it is
reproducible. `tar_finish` pads the archive to a multiple of
`w.record_blocks` 512-byte blocks: 20 by default, tar(1)'s 10240-byte
record. Set it to 1 for no padding beyond the two end blocks.

The writer uses a pax extended header when a field does not fit ustar:

- a name over 100 bytes that cannot be split at a `/` into a 155-byte
  prefix and a 100-byte name, or a link target over 100 bytes;
- a name, link target or owner name that is not ASCII;
- a size of 8 GiB or more;
- a uid or gid above 2097151, or below 0;
- an owner or group name over 32 bytes;
- a negative mtime, one of 8 GiB seconds or more, or one with a fractional
  part (`mtime_nanos`);
- any extra records put in `e.pax_keys` and `e.pax_values`.

To give a member's data in pieces, use `tar_begin(w, e, size, out)`, then
`tar_write` calls totalling `size` bytes, then `tar_end`. The caller may
empty `out` between any two calls.

### Streaming tar and tar.gz

`TarReader` is a state machine fed chunks cut anywhere. It never holds
member data. It holds one header block, the current long name or pax
header, and the pax global records. Each `tar_reader_step` reports one
event. Combined with tuff's `Inflater`, it reads a `.tar.gz` of any size
in constant memory:

```cave
use tuff::Format

// List a .tar.gz read from standard input, in constant memory.
fn main() -> i32 {
    var z = tuff::inflater_new(Format::Gzip, tuff::unlimited())
    var r = shard::tar_reader_new(&shard::tar_limits())
    var buf: bytes = seq_new()
    for i in 0..65536 {
        push(buf, 0)
    }
    while true {
        let n = fs::read(0, &mut buf)
        if n <= 0 {
            break
        }
        var plain: bytes = seq_new()
        match tuff::inflater_write(&mut z, buf[0:n], &mut plain) {
            Ok(done) => { }
            Err(e) => { return 1 }
        }
        var pos = 0
        var going = true
        while going {
            match shard::tar_reader_step(&mut r, &plain, pos) {
                Ok(step) => {
                    pos = step.next
                    let ev = shard::tar_event_code(step.event)
                    if ev == 1 {                    // Header: r.entry is the member
                        var line: bytes = seq_new()
                        std::append_i64_decimal(&mut line, r.entry.size)
                        push(line, ' ')
                        std::append_bytes(&mut line, &r.entry.name)
                        push(line, '\n')
                        let w = fs::write_all(1, &line)
                    }
                    // ev 2 is Data: plain[step.start:step.end]; 3 EntryEnd.
                    if ev == 0 || ev == 4 {         // NeedInput or End
                        going = false
                    }
                }
                Err(e) => {
                    var msg: bytes = seq_new()
                    shard::append_error(&mut msg, e)
                    push(msg, '\n')
                    let w = fs::write_all(2, &msg)
                    return 1
                }
            }
        }
    }
    match shard::tar_reader_finish(&mut r) {
        Ok(complete) => { return 0 }
        Err(e) => { return 1 }                      // the archive was cut short
    }
}
```

The events are `NeedInput` (0), `Header` (1), `Data` (2), `EntryEnd` (3)
and `End` (4). After `End`, the end-of-archive marker of two zero blocks,
the rest of the input is ignored. `tar_reader_finish` returns `Ok(true)`
if the marker was read. It returns `Ok(false)` if the input stopped
cleanly between members without it, which GNU tar also accepts. It
returns `Err(Truncated)` if the input stopped inside a header, data or
padding.

To write a `.tar.gz`, pass the writer's `out` through a `tuff::Deflater`
between calls (`examples/ctar` does).

### What the tar reader understands

- **Headers:** v7, ustar (with the 155-byte prefix) and GNU
  (`ustar  `). `entry.format` says which, or `Pax` when pax records
  applied.
- **Checksums:** accepted when they match the unsigned or the signed byte
  sum, as GNU tar does.
- **Numbers:** octal with leading spaces and a space or NUL terminator,
  or none; a blank field is 0. Any other byte is `TarNumber`. GNU base-256
  is read too: a first byte of 128 for positive and 255 for negative
  values.
- **GNU extensions:** `L` and `K` long names and link targets. An old GNU
  sparse member (`S`) is reported as `Sparse`, with `real_size` from the
  header.
- **pax:** `x` and `g` headers (and Solaris `X`). `path`, `linkpath`,
  `size`, `uid`, `gid`, `uname`, `gname` and `mtime` (with fractions and
  negative times) are applied. Local records override global ones, and
  a later record for a key replaces an earlier one. Other records, such as
  `atime` or `SCHILY.xattr.*`, are kept in `entry.pax_keys` and
  `entry.pax_values`. `GNU.sparse.*` records mark the entry `sparse`, with
  the real name and size.
- **Entry types:** all of them. Hard and symbolic links, devices,
  directories and FIFOs have size 0, as tar treats them. A regular member
  whose name ends in `/` is a directory. An unknown type is `Unknown`:
  `type_flag` has the byte, and its data is passed through.
- **Offsets:** `entry.header_offset` is where the member's first header
  starts (its long-name or pax header, if any). `entry.data_offset` is
  where its data starts.

A sparse member's data is the packed form. Shard reports it but does not
expand it.

### Path safety and extraction

Archive member names are untrusted. `classify_path` says whether a name
stays inside the directory it is extracted into. `classify_link` does the
same for a link target, judged from the directory that holds the link.

```cave
fn show(name: &str) {
    var line = std::bytes_from_str(name)
    push(line, ' ')
    std::append_i64_decimal(&mut line, shard::path_class_code(shard::classify_path(&std::bytes_from_str(name))) as i64)
    print(&line)
}

fn main() -> i32 {
    show("docs/a.txt")          // docs/a.txt 0    Safe
    show("")                    //  1              Empty
    show("/etc/passwd")         // /etc/passwd 2   Absolute
    show("C:\\boot.ini")        // C:\boot.ini 2   Absolute
    show("a/../../x")           // a/../../x 3     Escapes
    // A symbolic link is judged from the directory that holds it.
    let up = shard::classify_link(&std::bytes_from_str("a/b/link"), &std::bytes_from_str("../c"), true)
    let out = shard::classify_link(&std::bytes_from_str("link"), &std::bytes_from_str("../c"), true)
    print(shard::path_class_code(up))               // 0
    print(shard::path_class_code(out))              // 3

    // The extractors check every name before writing anything.
    var w = shard::tar_writer_new()
    var arc: bytes = seq_new()
    let a = shard::tar_add_file(&mut w, &std::bytes_from_str("fine.txt"), &std::bytes_from_str("ok"), &mut arc)
    let c = shard::tar_add_file(&mut w, &std::bytes_from_str("../evil.txt"), &std::bytes_from_str("x"), &mut arc)
    let f = shard::tar_finish(&mut w, &mut arc)
    match shard::tar_extract(&arc, &std::bytes_from_str("/tmp"), false, &shard::tar_limits()) {
        Ok(report) => { print(report.files) }
        Err(e) => {
            var msg: bytes = seq_new()
            shard::append_error(&mut msg, e)
            print(&msg)                             // unsafe member name refused, entry 1
        }
    }
    return 0
}
```

The rules are deliberately strict, as GNU tar's are:

- any `..` component makes a name `Escapes`, even one that would stay
  inside (`a/../b`);
- `\` counts as a separator as well as `/`;
- a drive letter with a colon (`C:`) makes a name `Absolute`;
- a NUL byte makes it `HasNul`.

There are three extractors:

- `tar_extract` takes a tar archive in a buffer;
- `TarExtractor` (`tar_extractor_new`, `tar_extract_chunk`,
  `tar_extract_finish`) takes a stream fed in chunks, gzip-decompressed
  first if need be;
- `zip_extract_all` takes an open ZIP archive.

They all behave the same way:

- They write regular files under a directory that must exist.
- With `overwrite` false, each file is created exclusively. An existing
  name is `Err(Io(17))` and is left untouched; that includes a symbolic
  link, which is not followed.
- Directories are skipped; a file whose directory is missing is
  `Err(Io(2))`. Links, devices, FIFOs and sparse members are counted in
  the report's `skipped` and not created.
- `tar_extract` and `zip_extract_all` check every name before they write
  anything. The streaming `TarExtractor` checks each member as it comes,
  so files before a refused member have already been written.

`extract_path(dir, name, out)` builds the path the extractors use. It
drops `.` and empty components.

### ZIP

A `ZipWriter` never seeks: it appends to `out`, which may be emptied
between calls, and keeps only the central directory until `zip_finish`.
A `ZipReader` reads through a `Source`: a buffer
(`source_from_bytes`, `zip_open_bytes`), a file it opens (`source_open`,
`zip_open_path`), or a seekable descriptor you own (`source_from_fd`).
Only the end records and the central directory are held in memory.

```cave
fn main() -> i32 {
    var w = shard::zip_writer_new()
    w.comment = std::bytes_from_str("made by shard")
    var out: bytes = seq_new()

    // A whole member: deflated (stored when that is not smaller).
    var o = shard::zip_options()
    shard::zip_options_set_time(&mut o, 1700000000)
    var text: bytes = seq_new()
    for i in 0..100 {
        std::append_str(&mut text, "all work and no play\n")
    }
    let a = shard::zip_add(&mut w, &std::bytes_from_str("dull.txt"), &text, &o, &mut out)
    let d = shard::zip_add_dir(&mut w, &std::bytes_from_str("empty"), &shard::zip_options(), &mut out)

    // A member given in pieces: written with a data descriptor.
    let b = shard::zip_begin(&mut w, &std::bytes_from_str("log.txt"), &shard::zip_options(), &mut out)
    let p1 = shard::zip_write(&mut w, &std::bytes_from_str("first line\n"), &mut out)
    let p2 = shard::zip_write(&mut w, &std::bytes_from_str("second line\n"), &mut out)
    let e = shard::zip_end(&mut w, &mut out)
    let f = shard::zip_finish(&mut w, &mut out)

    match shard::zip_open_bytes(out, &shard::zip_limits()) {
        Ok(reader) => {
            var z = reader
            print(len(z.entries))                           // 3
            print(&z.comment)                               // made by shard
            print(z.entries[0].size)                        // 2100
            print(z.entries[0].compressed_size)             // 41
            print(z.entries[0].year)                        // 2023
            print(z.entries[1].is_dir)                      // true
            let at = shard::zip_find(&z, &std::bytes_from_str("log.txt"))
            var log: bytes = seq_new()
            match shard::zip_read_entry(&mut z, at, &mut log) {
                Ok(v) => { print(&log) }                    // first line, second line
                Err(err) => { return 1 }
            }
        }
        Err(err) => { return 1 }
    }
    return 0
}
```

A member larger than memory is extracted a piece at a time. Each
`zip_stream_read` reads at most `z.chunk` compressed bytes (16384 by
default). The size and CRC-32 are checked when the last piece is
produced, so do not trust the output until the stream has ended:

```cave
// czip-like extraction of one member to standard output, streaming.
fn main() -> i32 {
    var path: bytes = seq_new()
    let g = args::get(1, &mut path)
    var limits = shard::zip_limits()
    limits.max_ratio = 1000                 // refuse members that claim more
    limits.max_total_size = 1073741824      // and archives over 1 GiB unpacked
    match shard::zip_open_path(&path, &limits) {
        Ok(reader) => {
            var z = reader
            match shard::zip_stream_open(&mut z, 0) {
                Ok(stream) => {
                    var s = stream
                    var piece: bytes = seq_new()
                    while true {
                        match shard::zip_stream_read(&mut z, &mut s, &mut piece) {
                            Ok(more) => {
                                let w = fs::write_all(1, &piece)
                                piece = seq_new()
                                if !more { break }
                            }
                            Err(e) => { return 1 }  // corrupt: CRC, size or data
                        }
                    }
                }
                Err(e) => { return 1 }              // encrypted, unknown method, bad header
            }
            shard::zip_close(z)
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            shard::append_error(&mut msg, e)
            push(msg, '\n')
            let w = fs::write_all(2, &msg)      // e.g. input/output error, errno 2
            return 1
        }
    }
}
```

### What the ZIP reader checks

- **End of central directory:** the reader searches the end of the file
  (room for the largest end record, its comment and the ZIP64 locator)
  for the end record, then reads the ZIP64 locator and end record when
  present. If several end records would fit, it takes the one whose
  comment ends exactly at the end of the file. Two such records are
  `ZipAmbiguousEnd`, since tools disagree on which is meant. With none,
  it takes the last record that fits, so trailing bytes are tolerated.
- **Self-extractor stubs:** a stub in front of the archive is detected
  from where the central directory really is (`z.prefix`), and every
  offset is adjusted for it.
- **Multi-volume archives** are `ZipMultiDisk`.
- **Central directory records:** each is parsed with bounds checks, and
  `ZipCentral` is reported when they do not fill the directory exactly.
- **Extra fields:** ZIP64 sizes and offsets; the extended timestamp
  (`0x5455`, giving `mtime` and `mtime_utc`); Info-ZIP Unix uid and gid
  (`0x7875`); the Info-ZIP Unicode Path (`0x7075`), checked against the
  CRC of the stored name.
- **Names:** UTF-8 when flag bit 11 is set or the name is ASCII,
  otherwise CP437 decoded to UTF-8 (`cp437_to_utf8`). The stored bytes are
  in `raw_name`.
- **Zip-bomb defences, at open:**
  - member count, central directory size, each declared size and the
    total, against `ZipLimits`;
  - optionally the declared expansion ratio;
  - members must not overlap. Each member's local header, name and
    compressed data must fit before the next member and the central
    directory; overlapping members are how small archives claim
    petabytes. `allow_overlap` turns this off.
- **Before extracting a member:** its local header must agree with the
  central directory on the name, method and encryption flag, and on the
  CRC and sizes. A member written with a data descriptor is checked
  against the descriptor instead, in any of its four layouts.
- **While extracting:**
  - stored data is copied;
  - deflated data is inflated with the declared size as the output limit,
    and must use exactly the declared compressed bytes;
  - the size and CRC-32 must match.
- **Unsupported members:** encrypted members (traditional or strong) are
  `ZipEncrypted`, and methods other than 0 and 8 are `ZipMethod`.

### The ZIP writer

- **Version made by:** Unix, so `unzip` restores modes.
- **Modes:** files default to 0644. `zip_add_dir` gives 0755 unless you
  set a mode. `zip_add_symlink` writes Info-ZIP's form: a stored member
  holding the target, with mode 0120777.
- **Names:** a name that is valid UTF-8 and not ASCII gets the UTF-8
  flag. Bytes that are not UTF-8 are stored as given, and readers will
  decode them as CP437.
- **Times:**
  - The MS-DOS time comes from the civil time in `ZipOptions`, default
    1980-01-01 00:00. Cave has no clock.
  - Years 1980 to 2107 are allowed; odd seconds round down.
  - `zip_options_set_time(o, seconds)` fills those fields from a Unix
    time as UTC. It also adds an extended-timestamp field with the exact
    value.
- **Compression:** `zip_add` deflates at `level` (default 6), and stores
  the member when deflating would not make it smaller.
- **Data descriptors:** `zip_begin`/`zip_write`/`zip_end` streams a
  member and ends it with a signed data descriptor.
- **ZIP64:**
  - It is used exactly where it is needed: 65535 or more members, or a
    size or offset that does not fit 32 bits.
  - A streamed member cannot know its size in advance. Without ZIP64 it
    is limited to 4000000000 bytes, and `zip_write` returns `Limit(8)`
    beyond that, before writing anything.
  - Set `o.zip64` to stream a larger member. Set `w.force_zip64` to
    write every member and the end records in ZIP64 form, for testing
    readers.
- **Comments:** `ZipOptions.comment` for a member and `w.comment` for the
  archive, each up to 65535 bytes.

### Errors

Every `Error` variant carries one number. For tar errors and structural
ZIP errors it is a byte offset; for errors in one ZIP member it is the
member index; for `Limit` and `Misuse` it is a code; for `Io` it is an
errno. `error_code(e)` gives the variant as a number from 1 to 26, since
enums cannot be compared with `==`. `error_value(e)` gives the number it
carries, and `append_error(out, e)` a one-line description.

| Error | When |
|---|---|
| `Truncated(offset)` | the input ends inside a header, member data or padding |
| `Io(errno)` | a read, seek, open or write failed (0 when the cause is unknown) |
| `Limit(code)` | a limit was passed: 1 long name, 2 pax header or global pax total, 3 member count, 4 total size, 5 member size, 6 central directory size, 7 more than a Cave buffer holds, 8 a field the format cannot hold |
| `Misuse(code)` | a writer called out of order: 1 a member is open, 2 none is open, 3 more data than declared, 4 less, 5 already finished, 6 an unusable name, 7 a bad argument |
| `TarChecksum`, `TarNumber`, `TarHeader`, `TarPax`, `TarSize` (offset) | a tar header whose checksum, numeric field, pax records or size is invalid |
| `ZipNoEnd(size)`, `ZipAmbiguousEnd`, `ZipEnd`, `ZipMultiDisk`, `ZipCentral` (offset) | the end records or the central directory are missing, ambiguous, malformed or multi-volume |
| `ZipLocal`, `ZipMismatch`, `ZipOverlap`, `ZipRatio` (index) | a bad local header, one that disagrees with the central directory, overlapping members, an expansion ratio over the limit |
| `ZipEncrypted`, `ZipMethod` (index) | an encrypted member, a method other than stored and deflate |
| `ZipData`, `ZipCrc`, `ZipSize`, `ZipDescriptor` (index) | corrupt compressed data, a wrong CRC-32 or size, a data descriptor that disagrees |
| `ZipIndex(index)` | no member with that index |
| `UnsafePath(index)` | an extractor refused a member name |

## API

Types:

- tar: `TarEntry`, `EntryKind`, `TarFormat`, `TarLimits` (`max_name`,
  `max_pax`), `TarReader`, `TarStep`, `TarEvent`, `TarArchive`,
  `TarWriter`, `TarExtractor`;
- ZIP: `ZipEntry`, `ZipLimits` (`max_entries`, `max_entry_size`,
  `max_total_size`, `max_ratio`, `max_central_size`, `allow_overlap`),
  `ZipReader`, `ZipStream`, `Source`, `ZipOptions`, `ZipWriter`;
- shared: `ExtractReport` (`files`, `bytes`, `skipped`), `PathClass`,
  `Civil`, `Error`.

| Function | What it does |
|---|---|
| `tar_read(data: &[u8], limits: &TarLimits) -> Result<TarArchive, Error>` | every member header of an archive in a buffer |
| `tar_find(a: &TarArchive, name: &[u8]) -> i32` | index of the last member with that name, or -1 |
| `tar_entry_data(a: &TarArchive, index: i32, data: &[u8], out: &mut bytes) -> bool` | append a member's data |
| `tar_limits() -> TarLimits` | names to 64 KiB, pax headers to 1 MiB |
| `tar_reader_new(limits: &TarLimits) -> TarReader` | a streaming reader |
| `tar_reader_step(r: &mut TarReader, chunk: &[u8], pos: i32) -> Result<TarStep, Error>` | the next event from `chunk[pos:]` |
| `tar_reader_finish(r: &mut TarReader) -> Result<bool, Error>` | the input has ended: was the end marker read? |
| `tar_event_code(e: TarEvent) -> i32`, `kind_code(k: EntryKind) -> i32`, `tar_format_code(f: TarFormat) -> i32` | enum values as numbers |
| `tar_entry(name: &[u8]) -> TarEntry` | a regular-file entry, mode 0644 |
| `tar_dir_entry`, `tar_symlink_entry`, `tar_hardlink_entry` | other entry kinds |
| `tar_entry_clone(e: &TarEntry) -> TarEntry` | a copy |
| `tar_writer_new() -> TarWriter` | a writer |
| `tar_add(w, e: &TarEntry, data: &[u8], out: &mut bytes) -> Result<bool, Error>` | a whole member |
| `tar_add_file`, `tar_add_dir`, `tar_add_symlink`, `tar_add_hardlink` | members with default metadata |
| `tar_begin(w, e, size: i64, out)`, `tar_write(w, chunk, out)`, `tar_end(w, out)` | a member in pieces |
| `tar_finish(w: &mut TarWriter, out: &mut bytes) -> Result<bool, Error>` | the end marker and record padding |
| `tar_extract(data: &[u8], dir: &[u8], overwrite: bool, limits: &TarLimits) -> Result<ExtractReport, Error>` | extract an archive in a buffer |
| `tar_extractor_new(dir: &[u8], overwrite: bool, limits: &TarLimits) -> TarExtractor` | a streaming extractor |
| `tar_extract_chunk(x: &mut TarExtractor, chunk: &[u8]) -> Result<bool, Error>` | extract from the next piece; `Ok(true)` at the end marker |
| `tar_extract_finish(x: &mut TarExtractor) -> Result<ExtractReport, Error>` | check the end and report |
| `zip_open(source: Source, limits: &ZipLimits) -> Result<ZipReader, Error>` | read the end records and central directory |
| `zip_open_bytes(data: bytes, limits)`, `zip_open_path(path: &[u8], limits)` | the same over a buffer or a file |
| `zip_limits() -> ZipLimits` | the default limits |
| `zip_close(z: ZipReader)` | close a file the reader opened |
| `zip_find(z: &ZipReader, name: &[u8]) -> i32` | index of the last member with that name, or -1 |
| `zip_data_offset(z: &mut ZipReader, index: i32) -> Result<i64, Error>` | check the local header; where the data starts |
| `zip_read_entry(z, index: i32, out: &mut bytes) -> Result<bool, Error>` | extract a member whole |
| `zip_stream_open(z, index) -> Result<ZipStream, Error>`, `zip_stream_read(z, s, out) -> Result<bool, Error>` | extract a member in pieces |
| `zip_extract_to_path(z, index, path: &[u8], overwrite: bool) -> Result<i64, Error>` | stream a member to a new file |
| `zip_extract_all(z: &mut ZipReader, dir: &[u8], overwrite: bool) -> Result<ExtractReport, Error>` | extract every regular member |
| `source_from_bytes(data: bytes) -> Source`, `source_from_fd(fd: i32) -> Result<Source, Error>`, `source_open(path: &[u8]) -> Result<Source, Error>`, `source_close(s: Source)` | inputs for the reader |
| `source_read_at(s: &mut Source, offset: i64, n: i32, out: &mut bytes) -> Result<bool, Error>` | read N bytes at an offset |
| `zip_writer_new() -> ZipWriter`, `zip_options() -> ZipOptions` | a writer; member defaults |
| `zip_options_set_time(o: &mut ZipOptions, seconds: i64)` | MS-DOS time and extended timestamp from a Unix time |
| `zip_add(w, name: &[u8], data: &[u8], o: &ZipOptions, out) -> Result<bool, Error>` | a whole member |
| `zip_add_dir(w, name, o, out)`, `zip_add_symlink(w, name, target, o, out)` | a directory, a symbolic link |
| `zip_begin(w, name, o, out)`, `zip_write(w, chunk, out)`, `zip_end(w, out)` | a member in pieces, with a data descriptor |
| `zip_finish(w: &mut ZipWriter, out: &mut bytes) -> Result<bool, Error>` | the central directory and end records |
| `cp437_to_utf8(raw: &[u8], out: &mut bytes)` | decode a CP437 name |
| `classify_path(name: &[u8]) -> PathClass`, `is_safe_path(name: &[u8]) -> bool` | is a member name safe to extract? |
| `classify_link(entry_name: &[u8], target: &[u8], symbolic: bool) -> PathClass` | is a link target safe? |
| `path_class_code(c: PathClass) -> i32` | 0 Safe, 1 Empty, 2 Absolute, 3 Escapes, 4 HasNul |
| `extract_path(dir: &[u8], name: &[u8], out: &mut bytes) -> bool` | where a safe member goes |
| `write_file(path: &[u8], data: &[u8], overwrite: bool) -> Result<bool, Error>` | write a buffer to a new file |
| `civil_to_unix(year, month, day, hour, minute, second) -> i64`, `unix_to_civil(seconds: i64) -> Civil` | UTC calendar conversion |
| `error_code(e: Error) -> i32`, `error_value(e: Error) -> i64`, `append_error(out: &mut bytes, e: Error)` | inspect and describe an error |

## Limits

- **No file metadata from the system.** Cave cannot list directories, stat
  files, or create directories, links or devices, so:
  - the writers store whatever mode, owner and time the caller gives (by
    default 0644, owner 0, and time 0 or 1980-01-01);
  - the extractors write regular files only, into directories that
    exist, and do not set modes or times.
- **Sparse members** (old GNU `S` and pax `GNU.sparse.*`) are reported
  with `sparse` and `real_size`, but their data is the packed form and is
  not expanded. The writer cannot write them.
- **tar headers:** the GNU multivolume (`M`), volume label (`V`) and
  dumpdir (`D`) types are passed through as `Unknown`. A pax record with an
  empty value is ignored rather than deleting a global record. The writer
  writes no atime or ctime, and the name of its pax header is
  `PaxHeaders/<last component>`.
- **ZIP methods:** only stored (0) and deflate (8). No encryption,
  Deflate64, bzip2, LZMA, Zstandard or multi-volume archives. `made_by` is
  always Unix.
- **ZIP times:** the reader does not convert MS-DOS times from local time
  (Cave has no time zone data). `mtime` is the MS-DOS time read as UTC,
  unless an extended timestamp gives the exact value (`mtime_utc`).
- **Sizes:** a Cave buffer holds at most 2147483647 bytes.
  - `zip_read_entry` refuses (`Limit(7)`) a member that would not fit:
    stream it instead. `tar_entry_data` works on a buffer, so on such
    archives too.
  - The streaming readers and writers handle members of any size (ZIP64
    and pax `size`); the release test used a 200 MiB member.
- **Central directory in memory:** the ZIP reader holds the whole central
  directory, up to `max_central_size` (256 MiB by default), and the
  writer holds the one it is building (about 50 bytes plus the name per
  member).
- **Ambiguous end records:** two plausible end records at the end of the
  file, as when an archive comment contains a well-formed empty end
  record, are refused, where some tools pick one.
- **Duplicate member names:** `tar_find` and `zip_find` give the last
  one. An extractor with `overwrite` false stops at the second copy with
  `Io(17)`.

## Examples

`examples/ctar` lists, extracts and creates tar archives, gzip-compressed
or not. `examples/czip` does the same for ZIP archives:

```sh
quarry build --compiler /path/to/cave --manifest examples/ctar/quarry.manifest
examples/ctar/quarry-out c notes.tar.gz a.txt b.txt   # gzip because of the name
examples/ctar/quarry-out t notes.tar.gz               # a.txt, b.txt
tar -xzf notes.tar.gz                                 # GNU tar reads it
tar -czf other.tgz dir && examples/ctar/quarry-out x other.tgz

quarry build --compiler /path/to/cave --manifest examples/czip/quarry.manifest
examples/czip/quarry-out c notes.zip a.txt b.txt
examples/czip/quarry-out l notes.zip
unzip -t notes.zip
zip -r other.zip dir && examples/czip/quarry-out x other.zip
```

Both refuse unsafe member names during extraction. They never replace an
existing file, and they report members they cannot place, exiting with
status 1. Memory use does not depend on the archive: ctar reads 64 KiB
at a time; czip extracts in 16 KiB pieces of compressed data, and reads
a file to add whole only up to 16 MiB, streaming larger ones.

## Tests

```sh
cave test tests/shard_test.cave --dep shard=src --dep tuff=../tuff/src --timeout 120
```

315 tests, covering:

- 19 small archives written by GNU tar 1.35 (gnu, oldgnu sparse, pax,
  pax sparse, ustar and v7 formats), bsdtar, Python's `tarfile` (GNU
  base-256 numbers, devices, pax global headers, fractional times),
  Info-ZIP zip 3.0 (plain, Unix extra fields, stored, `-fz` ZIP64,
  encrypted, bzip2, written to a pipe with data descriptors), Python's
  `zipfile` (ZIP64 local extra) and 7-Zip, with every field checked
  against what Python reads from them;
- tar headers built byte by byte for each numeric form and each error,
  the checksum rules, every pax record and malformed record, the GNU long
  names, the end marker and truncation at every point;
- the tar writer's ustar/pax decisions at every limit, and round trips
  through the buffer and streaming readers at chunk sizes down to 1
  byte, including through tuff's gzip;
- ZIP end-record search (comments, trailing data, stubs, ambiguity), each
  zip-bomb defence and limit, local-header and data-descriptor mismatches,
  corrupt data, CRC and size errors, CP437 and Unicode Path names, 65536
  members, and forced ZIP64;
- truncation of ZIP archives at every length, mutation of every byte of
  several tar and ZIP archives, and the extractors (refusal before
  writing, existing files, missing directories), all checked not to
  trap.

### Cross-checks

Beyond the test file, scripts compared Shard with the system tools. They
are kept in the quarry collection's `_crosscheck/shard` folder.

**tar** (`diff_tar.py`, 150 rounds of random trees):

- 1719 archives were written by GNU tar (gnu, oldgnu, pax, posix, ustar
  and v7, with and without `--sparse`), bsdtar (pax, gnutar, ustar, v7)
  and Python's `tarfile` (ustar, GNU, pax).
  - Their 19633 members were read by Shard's streaming reader at random
    chunk sizes from 1 byte up.
  - Every field and the CRC of every member's data agreed with
    `tarfile`.
- 150 archives were written by Shard from random specifications: long
  and non-ASCII names, ids past the octal range, owner names over 32
  bytes, times to 99999999999 with nanoseconds, links, directories and
  streamed members.
  - `tarfile` read all 726 members back with every field equal.
  - GNU tar and bsdtar each listed and extracted all 150, and the
    extracted trees (contents, modes, nanosecond mtimes, links) matched.

**ZIP** (`diff_zip.py`, 300 rounds):

- 4500 archives were written by Info-ZIP zip (default, `-0`, `-9`, `-fz`,
  `-y`, `-X`, encrypted, to a pipe, with comments), 7-Zip, bsdtar (deflate
  and store) and Python's `zipfile` (stored, deflated, forced ZIP64,
  unseekable output).
  - Shard read their 36251 members from memory and from a file
    descriptor.
  - Names, comments, times, modes, flags, extended timestamps and
    extracted data agreed with an independent reading in Python.
  - All 995 encrypted members were refused as `ZipEncrypted`.
- 300 archives were written by Shard: stored, deflated and streamed
  members, forced ZIP64, directories, symbolic links, UTF-8 names, and
  comments. All 300 passed `zipfile`'s `testzip`, `unzip -t`, `7z t` and
  `bsdtar -t`, and `unzip` extracted identical trees.

**Large files** (`big_test.py`, the examples built with `--release`): a
200 MiB file (a quarter random, the rest text) went through each tool in
turn:

| Step | Seconds | Peak RSS |
|---|---|---|
| `ctar c big.tar.gz` (gzip level 6) | 8.1 | 2.9 MiB |
| GNU `tar xzf` of that, compared | 0.5 | |
| `ctar t` of a GNU `tar czf` archive | 1.1 | 1.6 MiB |
| `ctar x` of the same | 1.2 | 1.6 MiB |
| `ctar c big.tar` (no compression) | 0.6 | 2.1 MiB |
| `czip c big.zip` (streamed, deflated) | 7.9 | 3.1 MiB |
| `unzip -t`, `7z t`, `unzip` of that | ok | |
| `czip x` of an Info-ZIP archive | 1.5 | 1.7 MiB |

Every extracted file was compared byte for byte with the original. The
measurements were taken on an AMD Ryzen 9 8945HX. Compression time is
tuff's deflate; reading is dominated by inflate and CRC-32. Peak RSS is
VmHWM sampled every 10 ms. An unoptimised build (what `quarry build`
makes) is several times slower.
