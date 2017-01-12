# 在 Windows 平台上编译
## 要求
要在 Windows 平台上进行编译，需要用到以下软件：
- Visual C++，[Visual Studio 社区版](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)（推荐），从最低2013版（12.0）到最高2015版（14.0）。请确保阅读接下来安装 Visual Studio 的说明，否则您有可能需要重新运行/下载来进行安装。
- [Python 2.7+](https://www.python.org/downloads/) （3.0版本还未测试）。建议使用32位版本。
- [Pywin32 Python Extension](https://sourceforge.net/projects/pywin32/files/pywin32/) 用于并行创建（能极大提高创建速度）。
- [Scons](http://www.scons.org/) 创建系统。

## 设置 Scons
Python 会在 path 中添加解释器。它通常会安装在 `C:\Python` （或者 `C:\Python[Version]`）。Scons 安装在 Python 里面并提供名为 “scons.bat” 的命令行文件。这个文件的位置可以添加到 path，也可以拷贝到 `C:\Python` ，与可执行解释器放在一起。

为了检查你是都正确地安装了 Python 和 Scons，你可以在 Windows 控制台中（cmd.exe）输入 `python --version` 和 `scons --version`。

如果上面的指令不能正确执行，请确保你已经将安装后的 Python 添加到环境变量的 PATH 中，然后再次检查。

## 设置 Pywin32
Pywin32 用于在多核处理器下进行-j（平行）创建的工具（使用32位的 Python 的情况下）。开始创建时，如果 Scons 在解析 SConstruct 创建指令中报出关于 Pywin32 的警告，你需要确保在 [Sourceforge网站](https://sourceforge.net/projects/pywin32/files/pywin32/) 获取的 Pywin32 版本与你所安装的 Python 版本对应。

Amd64 版本的 Pywin32 （如 “pywin32-220.win-amd64-py2.7.exe”）对应64位的 Python。改变 py 后面的数字对应来获得与你所安装Python的版本对应的安装包（可以用上面提到的 `python --version` 来获得版本号）。