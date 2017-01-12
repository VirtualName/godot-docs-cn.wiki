# 在Windows平台上编译
## 要求
要在Windows平台上进行编译，需要用到以下软件：
- Visual C++，[Visual Studio 社区版](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)（推荐），从最低2013版（12.0）到最高2015版（14.0）。请确保阅读接下来安装 Visual Studio 的说明，否则您有可能需要重新运行/下载来进行安装。
- [Python 2.7+](https://www.python.org/downloads/) （3.0版本还未测试）。建议使用32位版本。
- [Pywin32 Python Extension](https://sourceforge.net/projects/pywin32/files/pywin32/) 用于并行创建（能极大提高创建速度）。
- [Scons](http://www.scons.org/) 创建系统。