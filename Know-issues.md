List known issues here. Update: 2021-10-31

- [IME] Some input method like sougou may not work for electerm
- [Mac] The mac-arm release may not work, still in experimental build phase.
- [Serialport] Drop Serialport after v1.10.14, you can use v1.10.14 if you need it.
- [Support full screen in mac, snap in windows] You can try turn on use system menu bar in settings.
- [Command line use] Check https://github.com/electerm/electerm/wiki/Command-line-usage
- [sftp] Do not support transfering folders with many sub folders, you may try the compress and transfer menu for folders
- [rz] When upload file with rz command, for file > 1M, may not end properly, and may not update progress, but still upload in background.