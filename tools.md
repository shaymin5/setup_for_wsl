# 方便的工具安装说明

## Windows

- scoop
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```
- everything
```powershell
scoop install everything
```
- powertoys
```powershell
winget install --id Microsoft.PowerToys --source winget
```
安装[everything插件](https://github.com/lin-ycv/EverythingPowerToys)

## WSL

<a id="nvim"></a>
- 一篮子安装nvim, yazi, zoxide等
```bash
sudo snap install nvim --classic
sudo snap install yazi --classic
sudo apt install ffmpeg 7zip jq poppler-utils fd-find ripgrep fzf zoxide imagemagick
```
安装Node.js
