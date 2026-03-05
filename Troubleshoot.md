## Run electerm from command line（从命令行运行electerm）

- Mac: `/Applications/electerm.app/Contents/MacOS/electerm`
- Linux: `path/to/electerm`
- Windows: `path\to\electerm.exe`

## Clear electerm data（清除electerm数据）

- Mac: `rm -rf ~/Library/Application\ Support/electerm*`
- Linux: `rm -rf ~/.config/electerm`
- Windows: delete `C:\Users\your-user-name\AppData\Roaming\electerm`

## Clear electerm config data（清除electerm 配置数据）

- Mac: `rm -rf ~/Library/Application\ Support/electerm/users/default_user/electerm_data.db && rm -rf ~/Library/Application\ Support/electerm/users/default_user/electerm.data.nedb`
- Linux: `rm -rf ~/.config/electerm/users/default_user/electerm_data.db && rm -rf ~/.config/electerm/users/default_user/electerm.data.nedb`
- Windows: delete `C:\Users\your-user-name\AppData\Roaming\electerm\users\default_user\electerm_data.db` && delete `C:\Users\your-user-name\AppData\Roaming\electerm\users\default_user\electerm.data.nedb`

## electerm data folder（electerm数据文件夹）

- Mac: `~/Library/Application\ Support/electerm/users/default_user`
- Linux: `~/.config/electerm/users/default_user`
- Windows: `C:\Users\your-user-name\AppData\Roaming\electerm\users\default_user`


## Dev in Ubuntu
By [damosse31](https://github.com/electerm/electerm/commits?author=damosse31)

If you encounter some errors when running ```npm run app``` like ```libatk1.0.so.0: cannot open shared object file``` or ```libgtk-3.so.0: cannot open shared object file``` you need to install some required libraries (example for Ubuntu in WSL 2) :

```bash
sudo apt install libatk1.0-0 libatk1.0-dev libatk-bridge2.0-0 libatk-bridge2.0-dev libgtk-3-0 libgtk-3-dev
```
