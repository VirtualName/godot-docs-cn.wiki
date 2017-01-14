## 要求
要编译 Windows 版本，需要用到以下软件：
- Visual C++，[Visual Studio 社区版](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)（推荐），从最低2013版（12.0）到最高2015版（14.0）。**请确保阅读接下来安装 Visual Studio 的说明，否则您有可能需要重新运行/下载来进行安装**。
- [Python 2.7+](https://www.python.org/downloads/) （3.0版本还未测试）。建议使用32位版本。
- [Pywin32 Python Extension](https://sourceforge.net/projects/pywin32/files/pywin32/) 用于并行创建（能极大提高创建速度）。
- [Scons](http://www.scons.org/) 创建系统。

## 设置 Scons
Python 会在 path 中添加解释器。它通常会安装在 `C:\Python` （或者 `C:\Python[Version]`）。Scons 安装在 Python 里面并提供名为 “scons.bat” 的命令行文件。这个文件的位置可以添加到 path，也可以拷贝到 `C:\Python` ，与可执行解释器放在一起。

为了检查你是都正确地安装了 Python 和 Scons，你可以在 Windows 控制台中（cmd.exe）输入 `python --version` 和 `scons --version`。

如果上面的指令不能正确执行，请确保你已经将安装后的 Python 添加到环境变量的 PATH 中，然后再次检查。

## 设置 Pywin32
Pywin32 用于在多核处理器下进行 -j（并行）创建的工具（使用32位的 Python 的情况下）。开始创建时，如果 Scons 在解析 SConstruct 创建指令中报出关于 Pywin32 的警告，你需要确保在 [Sourceforge网站](https://sourceforge.net/projects/pywin32/files/pywin32/) 获取的 Pywin32 版本与你所安装的 Python 版本对应。

Amd64 版本的 Pywin32 （如 “pywin32-220.win-amd64-py2.7.exe”）对应64位的 Python。改变 py 后面的数字对应来获得与你所安装Python的版本对应的安装包（可以用上面提到的 `python --version` 来获得版本号）。

## Visual Studio 安装说明
如果安装的是2015版的 Visual Studio ，请确保选择**自定义（Custom）**模式进行安装，而非**标准（Typical）**模式，并且需要勾选上 C++ 选项（以及其它你想要的）。Visual Studio安装程序默认不会勾选 C++ 选项。VS2015版是唯一一个把 C++ 作为选项的版本。

如果你已经不小心用了**标准（Typical）**模式进行安装，请重新运行你在网上下载的VS安装程序，他会显示一个**修改（Modify）模式**的按钮。如果你运行的是控制面板卸载程序中的程序，那么它只会显示一个修复按钮，这无法处理你上面出现的问题。

如果你使用的是 Express 版本的 VS 程序，请确保你的 VS 可以编译 **\*C++, Desktop***

## 下载 Godot 源码
[Godot](https://github.com/godotengine/godot) 源码托管于 GitHub 上。建议使用 [Git](https://git-scm.com/) 进行下载（复制）。

接下来的教程会以你的源码放在 `C:\godot` 路径下为前提进行说明。

## 编译
当前并不能通过 Windows 控制台（cmd.exe）来使用 Scons 对源码进行编译，这是因为编译需要用到的 Scons 和 Visual C++ 并不在当前的环境变量当中。

因此，你需要启动 Visual Studio 命令提示窗（command prompt）。因为它建立的环境满足使用 Scons 进行编译的条件。它们通常有下列相近的名称（对应你的 Visual Studio 版本）：
- “Developer Command Prompt for VS2013”
- “VS2013 x64 Native Tools Command Prompt”
- “VS2013 x86 Native Tools Command Prompt”
- “VS2013 x64 Cross Tools Command Prompt”
- “VS2013 x86 Cross Tools Command Prompt”

你至少能够在开始菜单中找到对应 Visual Studio 版本的 Developer Command Prompt。

Visual Studio 也有可能没有创建上面提到的快捷方式，这时你可以使用搜索选项搜索以下位置：

```
Win 7:
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2015\Visual Studio Tools
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2013\Visual Studio Tools
```

如果你已经找到 Developer Command ，现在你将可以编译32位版本的 Godot。如果你想要64位版本，则需要手动设置提示窗。

如果你没有找到上面提及的快捷方式，章节 “提示窗是如何工作的” 将会阐述如何创建这些提示窗。

### 关于 Developer/Tools Command Prompts 和 Visual C++ 编译器
你需要了解少量关于控制台和编译器是如何工作的知识。

你所安装的 Visual Studio 会自动把几种 Visual C++ 编译器给装好，他们或多或少看上去很像，但是每种 cl.exe（Visual C++ compiler）将会编译出不同版本的 Godot（32或64版本，不支持 ARM 编译器）。

**Developer Command Prompt** 会使用32位的 C++ 编译器创建32位版本的 Godot。

使用 **Native Tools Prompt**（上面提到的）时，则会用32位的 cl.exe 来编译32位版本的程序（x86 Native Tools Command Prompt），用64位的 cl.exe 来编译64位版本的程序（x64 Native Tools Command Prompt）。

使用 **Cross Tools Prompt**时，则会用一种版本（例如32位）的 cl.exe 来编译另一种版本（64位）的程序（x86 Native Tools Command Prompt），用64位的 cl.exe 来编译64位版本 Godot（x64 Native Tools Command Prompt）。你可能知道，32位版本的 Windows 系统是不能运行64位版本程序的，但有可能你还是需要编译64位版本。

比如：
- “VS2013 x64 Cross Tools Command Prompt” 会用32位版本的 cl.exe 编译出64位版本的应用。
- “VS2013 x86 Cross Tools Command Prompt” 会用64位版本的 cl.exe 编译出32位版本的应用，这个在程序需要运行在32位 Windosws 时非常有用。

在64位版本的 Windows 上，你可以运行上面所有的提示窗和编译器（cl.exe）,这是因为64位版本 Windows 可以运行32位版本的应用。32位版本的 Windows 不能运行64位程序，所以甚至 Visual Studio 安装程序都不会安装上面提到的部分提示窗快捷方式。

你需要选择 **Developer Console** 和正确的 **Tools Prompt** 来创建正确版本的 Godot。如果你不能确定 Cross Compile Prompts 是如何工作的，那么就只使用 Native Prompts。

### 运行 SCons
当你打开 **Developer Console/Tools Console Prompt** ，进入 Godot 引擎源码的根目录，并输入：
```shell
C:\godot> scons platform=windows
```
提示：如果你已经安装了 “Pywin32 Python Extension”，你就可以在 Scons 添加 -j 命令来进行并行创建，命令如下：
```
C:\godot> scons -j6 platform=windows
```
通常上讲，如果不是只有一两个，你至少可以设置和你电脑CPU内核数量相同的线程来编译 Godot，我的CPU是4核的，使用的是 -j6（6个线程），当然每台电脑的CPU花销不尽相同。总是，如果你已经安装好 “Pywin32 Python Extension”，你就可以在Scons中使用 -j 选项。

如果进行顺利，编译结果将会被放在 `C:\godot\bin\`，文件名为 `godot.windows.tools.32.exe` 或者 `godot.windows.tools.64.exe`。Scons 会自动检测编译器版本创建对应版本的程序。

### 提示窗真正所做的事情
Visual Studio command prompts 仅仅是启动标准命令提示窗的快捷方式，并且在你可以操纵之前运行一个批处理文件。这个批处理文件是 **vcvarsall.bat** 并且它会设置好环境变量，包括 PATH 变量，因此能够正确地运行对应版本的编译器。Developer Command Prompt 启动另一个叫做 **VsDevCmd.bat** 的文件，但 Godot/SCons 不需要这个文件以外的其它工具。

当你在用 VS2013 或者 VS2015 时，你也许需要手动创建快捷方式，可以使用下面的文件夹，或者把它们放在桌面或任务栏：
```
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2015\Visual Studio Tools
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2013\Visual Studio Tools
```

使用 `右键/新建/快捷方式` 在你希望的路径下创建快捷方式。

然后复制下面对应你所需工具的命令，并将他们填入快捷方式创建引导界面的 “路径” 和 “名称” 项中。如果需要，可以把路径固定到批处理文件。
- VS2013 在 “Microsoft Visual Studio 12.0” 文件夹中。
- VS2015 在 “Microsoft Visual Studio 14.0” 文件夹中。
- 以此类推。
```
名称: Developer Command Prompt for VS2013
路径: %comspec% /k ""C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\VsDevCmd.bat""

名称: VS2013 x64 Cross Tools Command Prompt
路径: %comspec% /k ""C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat"" x86_amd64

名称: VS2013 x64 Native Tools Command Prompt
路径: %comspec% /k ""C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat"" amd64

名称: VS2013 x86 Native Tools Command Prompt
路径: %comspec% /k ""C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat"" x86

名称: VS2013 x86 Cross Tools Command Prompt
路径: %comspec% /k ""C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat"" amd64_x86
```
在你创建快捷方式后，鼠标选择快捷方式并右键属性，你可以在这里（“开始”栏）选择命令提示窗的起始路径。

在 Visual Studio 或者 Visual C++ 的 Express 版本中，一些快捷方式（主要是64位编译器）不可用。所以在重建这些命令之前，请确定这些 cl.exe 可执行文件存在于以下位置中，这些文件是创建过程中真正需要的框架。
```
x86 (32bit) cl.exe
C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\cl.exe

x86 (32bit) cl.exe for crosscompiling to 64bit.
C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_amd64\cl.exe

x64 (64bit) cl.exe
C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64\cl.exe

x64 (64bit) cl.exe for crosscompiling to 32bit.
C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64_x86\cl.exe
```

也许你会想知道这些快捷方式到底在做些什么工作，他们实际上是执行了标准的带 /k 选项的 cmd.exe 程序，并且使用该程序运行一个批处理文件...
```
%comspec% - cmd.exe 的路径
\k - 保持命令提示窗不关闭的选项
剩余 - 通过 cmd.exe 执行的命令

cmd.exe \k(带了这个选项能保持 cmd.exe 在执行完命令后不关闭) ""runme.bat"" （运行这个程序）
```

### 如何自动创建 Godot
如果你想仅仅通过一个批处理文件来完成运行编译或者只是想运行在普通的 Windows Command Prompt 中，你需要下面的命令：
```
"C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86
```
并带上以下参数之一：
- x86 (用32位 cl.exe 编译 32位版本)
- amd64 (用64位 cl.exe 编译 64位版本)
- x86_amd64 (用32位 cl.exe 编译 64位版本)
- amd64_x86 (用64位 cl.exe 编译 32位版本)

之后可以运行 Scons：
```
scons platform=windows
```
或者你可以把所有工作放在一起做：
```
32位版本 Godot
"C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86 && scons platform=windows

64位版本 Godot
"C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" amd64 && scons platform=windows
```
