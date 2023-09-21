List known issues here. Update: 2023-09-21

- [connection lost after some time] Could try set keep alive interval to 0 or bigger
- [IME] Some input method like sougou may not work for electerm(某些输入法如搜狗不支持)
- [Support full screen in mac, snap in windows] You just need to turn on use system menu bar in settings.
- [Command line use] Check https://github.com/electerm/electerm/wiki/Command-line-usage
- [rz/sz] When upload file with rz command, for file > 1M, may not end properly, and may not update progress, but still upload in background. recommend use [https://github.com/trzsz/trzsz](trzsz) instead, a more modern and solid solution.