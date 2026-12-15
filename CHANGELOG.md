# Changelog

## 0.1.0

First version.

- tar reading: `tar_read` over a buffer and the chunk-fed `TarReader`
  (`tar_reader_new`, `tar_reader_step`, `tar_reader_finish`), which
  composes with tuff's gzip `Inflater`. Handles v7, ustar (prefix), GNU (`L`
  and `K` long names, base-256 numbers, old sparse members reported) and
  pax (`x`, `g` and `X` headers, fractional and negative times, the
  `GNU.sparse.*` records reported). Checks signed and unsigned checksums,
  parses octal fields tolerantly but strictly, and enforces `TarLimits`.
- tar writing: `TarWriter` (`tar_add`, `tar_begin`/`tar_write`/`tar_end`,
  `tar_finish`) writes ustar when the fields fit and a pax extended
  header otherwise (long or non-ASCII names, sizes of 8 GiB or more, large
  ids, long owner names, negative or fractional times, extra records).
  The output is deterministic, with record padding.
- ZIP reading: `ZipReader` over a `Source` (buffer, file or descriptor).
  It searches for the end record (comments, trailing data,
  self-extractor stubs, ambiguity) and reads ZIP64 end records and extra
  fields, extended timestamps, Info-ZIP Unix ids and Unicode paths, and
  CP437 names. Zip-bomb defences in `ZipLimits`: counts, sizes, totals,
  ratio, central directory size, overlapping members. Local headers and
  data descriptors are checked, and members are extracted whole or
  streamed with CRC-32 and size checks. Encryption and other methods are
  typed as unsupported.
- ZIP writing: `ZipWriter` (`zip_add`, `zip_add_dir`, `zip_add_symlink`,
  `zip_begin`/`zip_write`/`zip_end`, `zip_finish`). It never seeks, and
  writes stored or deflated members, Unix modes, the UTF-8 flag, MS-DOS
  times from a civil time (`zip_options_set_time` adds an extended
  timestamp) and comments. ZIP64 is automatic, with a force option.
- Path safety: `classify_path`, `classify_link`, `is_safe_path`,
  `extract_path`. The extractors `tar_extract`, `TarExtractor` and
  `zip_extract_all` write regular files into an existing directory and
  refuse unsafe names (`UnsafePath`).
- Helpers: `write_file`, `civil_to_unix`, `unix_to_civil`,
  `cp437_to_utf8`, `error_code`, `error_value`, `append_error`.
- Examples: `ctar` (t/x/c, with gzip) and `czip` (l/x/c).
