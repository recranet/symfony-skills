---
name: symfony-filesystem
description: File and path operations with symfony/filesystem - Filesystem (mkdir, copy, mirror, remove, rename, atomic dumpFile, readFile, tempnam) and Path (join, canonicalize, makeRelative). Use instead of raw mkdir/rename/copy/unlink/file_put_contents/file_get_contents or DIRECTORY_SEPARATOR concatenation whenever Symfony code touches the filesystem.
---

# symfony/filesystem

- Failures throw `IOException`, never return `false`; `readFile()` is the
  throwing `file_get_contents()`. `exists([...])` is true only if all exist.
- `dumpFile()` writes a temp file in the same directory (which must be
  writable) and renames it; it writes through a symlink to its target and
  keeps the existing file's permissions. `appendToFile(..., lock: true)` takes
  `LOCK_EX`.
- `rename($from, $to)` throws if the target exists unless `overwrite: true`.
- `copy()` skips when the target is not older than the source (mtime);
  `overwriteNewerFiles: true` always copies.
- `mirror($src, $dst, null, ['override' => true, 'delete' => true])`:
  `override` lifts the same rule, `delete` removes target files missing in the
  source. Symlinks are recreated as links unless `follow_symlinks => true`,
  which copies their targets (`copy_on_windows` is its deprecated name).
- `Path::join('/var/www', '/etc', 'a.ini')` is `/var/www/etc/a.ini`.
  `Path::canonicalize()` resolves `.`/`..` and `~` without touching the disk.
- Use `Path::makeRelative()`/`makeAbsolute()`, not
  `Filesystem::makePathRelative()` (absolute paths only, trailing slash).
- `Path::isBasePath($base, $path)` for "is inside" checks (`/base` vs
  `/basefoo`; an empty `$base` is deprecated, pass `/`).

https://symfony.com/doc/8.2/components/filesystem.html
