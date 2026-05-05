# Setup 说明

一台新的Windows电脑，从头开始配置wsl和opencode开发环境。
可选的其他便捷工具[安装说明](tools.md)

1. 安装wsl
```powershell(admin)
wsl --install
```

2. 安装windows terminal
方式1，通过scoop安装:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

scoop bucket add extras
scoop install windows-terminal
```
方式2，通过winget直接安装
```powershell
winget install --id Microsoft.WindowsTerminal -e
```

3. 安装[Agave Nerd Font](https://www.nerdfonts.com/font-downloads)

4. 在windows terminal里面配置以Ubuntu为默认，并配置字体，设置字体高度以适应中文字体。设置快捷键。

5. 配置starship
```bash
curl -sS https://starship.rs/install.sh | sh
starship preset tokyo-night -o ~/.config/starship.toml
```

6. 安装[neovim](tools.md#nvim)
7. 配置[自定义lazyvim](https://github.com/shaymin5/lazyvim_pythonIDE_config)
8. 安装gcc，为了nvim-tree-sitter的完整配置
```bash
sudo apt install build-essential
```

