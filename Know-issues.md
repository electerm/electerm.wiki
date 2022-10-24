List known issues here. Update: 2021-10-31

- [connection lost after some time]
from [markvandennieuwenhuizen](https://github.com/markvandennieuwenhuizen)
[10 hours ago](https://github.com/electerm/electerm/discussions/2655#discussioncomment-3951065)
Creating `~/.ssh/config` with this contents kept my connection alive.
```config
Host *
ServerAliveInterval 30
ServerAliveCountMax 2
```
- [IME] Some input method like sougou may not work for electerm(某些输入法如搜狗不支持)
- `Edit with...` menu, only some apps supported, like `code` (vscode), do not support absolute path, like `/xxx/vs code`.
- [Mac] The mac-arm release may not work, still in experimental build phase.
- [Support full screen in mac, snap in windows] You just need to turn on use system menu bar in settings.
- [Command line use] Check https://github.com/electerm/electerm/wiki/Command-line-usage
- [rz] When upload file with rz command, for file > 1M, may not end properly, and may not update progress, but still upload in background.