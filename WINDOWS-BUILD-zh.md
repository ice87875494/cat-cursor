# Windows 编译与验证

修改内容：设置窗口顶部常驻声音按钮、托盘静音操作、与原音效开关同步、静音不修改保存的音量。切换按钮本身不播放提示音。

## 编译

在 Windows 10/11 安装 .NET SDK，以及 Visual Studio Build Tools 的 .NET 桌面生成工具和 .NET Framework 4.8 开发工具。

在仓库根目录运行：

```powershell
dotnet build windows/CatCursor.csproj -c Release -o windows/out
```

运行 `windows/out/Cat Cursor.exe`。声音和语言资源已嵌入程序。

## 验证

1. 顶部按钮切换时，原「光标」页音效开关同步更新。
2. 托盘菜单静音时，已打开的设置窗口同步更新。
3. 调整音量后静音、取消静音、重启，音量应保持。
4. 静音时移动、点击、滚动和调节系统音量均不产生新的猫咪音效。
5. 保留自定义猫咪外观。

Windows 修改尚未在 Windows 编译或运行验证。Windows 原有短音效可能在静音后播放至结束；静音会阻止后续音效。Mac 版已编译并在实际界面验证顶部按钮、开关同步与音量保留；命令行自检末尾存在图形环境断言，不能视为完整自检通过。
