[英文原文](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-your-machine)

# **第一次安装CNTK或者更新至最新版本**
***
The Microsoft Cognitive Toolkit (CNTK) supports both 64-bit Windows and 64-bit Linux platforms.

You can install the complete source code of CNTK and build the binaries on your machine, but we also provide regular binary drops of the CNTK executables, including sample data and sample models.<br>

微软CNTK认知工具包同时提供了64位windows和64位linux的操作系统支持。<br>
你可以获取所有的CNTK源代码并且在自己的机器上创建二进制文件，不过我们同时还提供了编译好的CNTK可执行文件，包括样例数据和样例模型。
这里将讲述基于脚本的CNTK安装模式。<br>
下载CNTK二进制压缩包，后将其解压至合适目录。然后就可以开始安装了。<br>
1. 启动power shell：<br>
因为脚本需要运行在power shell模式下，所以先启动power shell，并设置安全模式。在命令行模式(cmd)输入：<br>
   `start powershell -executionpolicy remotesigned`<br>
2. 进入到windows版本的脚本安装目录<br>
   `cd $env:MYCNTKPATH\cntk\Scripts\install\windows`<br>
   (MYCNTKPATH为环境变量，通过 setx设置，如： setx MYCNTKPATH=c:\cntk-2-beta-10-win-64-gpu)<br>
3. 执行安装脚本<br>
   `.\install.ps1 -execute`<br>
运行时检测运行环境，并询问是否执行更改，全部确认<br>
**注意：**<br>
       1）在微软提供的说明中，首先是按照测试模式运行，没有给 -execute 参数，因此不会真实执行安装过程，执行完成会提示：因为没有执行标志，文件没有创建，确定安装时注意加上 **-execute**<br>
       2）安装过程会从Anaconda国外网站下载，速度会超级慢，甚至会失败，可以先从国内镜像站下载好([Anaconda3-4.1.1-Windows-x86_64.exe](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-4.1.1-Windows-x86_64.exe))，并复制到\installCache目录下<br>
       3)但是在安装Anaconda后，会执行从 https://api.anaconda.org 更新，依然奇慢无比，不晓得如何解决。<br>
       4)设置conda更新源来解决更新慢的问题：<br>
`conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/`
**下面是执行过程：**
***
PS C:\Users\ysf> cd C:\cntk\2-0-beta10-64-gpu\cntk\Scripts\install\windows\
PS C:\cntk\2-0-beta10-64-gpu\cntk\Scripts\install\windows> .\install.ps1 -Execute


This script will setup the CNTK prequisites and the CNTK Python environment onto the machine.
More help is given by calling 'get-help .\install.ps1' in your powershell environment.

The script will analyse your machine and will determine which components are required.
The required components will be downloaded in [C:\cntk\2-0-beta10-64-gpu\cntk\Scripts\install\windows\InstallCache]
Repeated operation of this script will reuse already downloaded components.

 - If required VS2015 Runtime will be installed
 - If required MSMPI will be installed
 - Anaconda3 will be installed into [C:\local\Anaconda3-4.1.1-Windows-x86_64]
 - A CNTK-PY35 environment will be created or updated in [C:\local\Anaconda3-4.1.1-Windows-x86_64\envs]
 - CNTK will be installed or updated in the CNTK-PY35 environment


1 - I agree and want to continue
Q - Quit the installation process

1
Determining Operations to perform. This will take a moment...

The following operations will be performed:
 * Setup CNTK PythonEnvironment 35
 * Setup/Update CNTK Wheel 35
 * Create CNTKPY batch file

Do you want to continue? (y/n)
y
Performing download operations
Download operations finished

Performing install operations
Setup/Update of CNTK Wheel 35 environment. Please be patient....
Processing c:\cntk\2-0-beta10-64-gpu\cntk\cntk\python\cntk-2.0.beta10.0-cp35-cp35m-win_amd64.whl
Installing collected packages: cntk
Successfully installed cntk-2.0.beta10.0
Install operations finished



CNTK v2 Python install complete.

To activate the CNTK Python environment and set the PATH to include CNTK, start a command shell and run
   C:\cntk\2-0-beta10-64-gpu\cntk\scripts\cntkpy35.bat

Please checkout tutorials and examples here:
   C:\cntk\2-0-beta10-64-gpu\cntk\Tutorials
   C:\cntk\2-0-beta10-64-gpu\cntk\Examples