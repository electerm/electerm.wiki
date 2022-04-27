### ubuntu 16.04+

start panel => startup applications => add =>

name: electerm, command: electerm --autohide

### windows

create electerm.exe's shortcut and move the shortcut to `%appdata%\Microsoft\Windows\Start Menu\Programs\Startup`

### Mac OS

create `electerm.sh` with content:

```bash
/Applications/electerm.app/Contents/MacOS/electerm --autohide
```

```
# make it exe
chmod +x electerm.sh
```

Then from settings -> Users & Groups -> Your-user -> login items -> add `electerm.sh`