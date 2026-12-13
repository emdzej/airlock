# Backlog

Ideas that aren't committed or scheduled. Shipped features live in the
[Changelog](https://github.com/emdzej/airlock/blob/main/CHANGELOG.md).

## Flash: verify after write

Optional verify pass after a flash: re-read the device and hash-compare
against what was written. Roughly doubles the time, so it should be a UI
toggle (e.g. `?verify=1`). Progress over the same SSE stream as the write,
reported as a separate `verify` stage.

## Flash: `.zip` images

Some OS images ship as a `.zip` with a single `.img` inside. `archive/zip`
needs random access (the central directory is at the end), so a streamed
upload can't be decompressed on the fly the way `.xz` / `.gz` are. Options:
stream-parse local file headers (works for the common single-entry,
non-data-descriptor case), or keep requiring users to extract locally.
Detect by magic bytes rather than filename.

## Removable-media check for destructive targets

In addition to `ID_BUS=usb` and the OS-disk refusal, only offer format /
flash targets whose `/sys/class/block/<dev>/removable` is `1`, or at least
warn in the confirm dialog when it isn't (USB SSDs typically report `0`,
so a hard refusal would be too strict).

## iPhone or iPad as the airlock (no Pi)

Plug a drive into an iPhone or iPad and use it from the Mac: a "Share
this drive" screen in the iOS app that turns the device into a
temporary Airlock while the app is open.

- **Access:** the user picks the drive once in the folder picker
  (`UIDocumentPickerViewController`); the app keeps a security-scoped
  bookmark and reads and writes the whole volume while it's attached.
  iOS gives no notice of a drive being plugged in, so the app resolves
  the bookmark when it opens.
- **Serving:** a small HTTP server (Network.framework) answering the
  airlockd API subset for drives, browse, upload and download, and
  advertised as `_airlock._tcp`. The Mac app then finds it like any
  Airlock and hides the device tools for this kind of host. WebDAV on
  top would let Finder mount it (Connect to Server) without SMB.
- **Limits:** files only. No format, flash, dump, SMART, burn or fsck:
  iOS has no raw device access. It serves only while the app is in the
  foreground with the screen on; iOS suspends it in the background.
  Spinning hard drives often need a powered hub.
- **Security:** weaker than the Pi. iOS never runs anything from a
  drive, but a BadUSB stick posing as a keyboard does type into an
  iPad. Present it as "no Pi needed", not as the hardened setup.
- **First step:** an hour's spike on a real iPad. Check that the
  bookmark survives unplugging and replugging the same drive, and that
  the server stays reachable while the screen is on.
- **Effort:** roughly one to two weeks for the files-only version,
  plus a few days for WebDAV.
