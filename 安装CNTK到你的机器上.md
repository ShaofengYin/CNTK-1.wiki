[英文原文](https://github.com/Microsoft/CNTK/wiki/Setup-CNTK-on-your-machine)

# **第一次安装CNTK或者更新至最新版本**
***
The Microsoft Cognitive Toolkit (CNTK) supports both 64-bit Windows and 64-bit Linux platforms.

You can install the complete source code of CNTK and build the binaries on your machine, but we also provide regular binary drops of the CNTK executables, including sample data and sample models.

微软CNTK认知工具包同时提供了64位windows和64位linux的操作系统支持。
你可以获取所有的CNTK源代码并且在自己的机器上创建二进制文件，不过我们同时还提供了编译好的CNTK可执行文件，包括样例数据和样例模型。
这里将讲述基于脚本的CNTK安装模式。
下载CNTK二进制压缩包，后将其解压至合适目录。因为脚本需要运行在power shell模式下，所以先启动power shell，并设置安全模式
1. 启动power shell：
启动命令行模式(cmd)，并输入：
   start powershell -executionpolicy remotesigned
2. 进入到windows版本的脚本安装目录
   cd $env:MYCNTKPATH\cntk\Scripts\install\windows
   (MYCNTKPATH为环境变量，通过 setx设置，如： setx MYCNTKPATH=c:\cntk-2-beta-10-win-64-gpu)
3.执行安装脚本
   .\install.ps1 -execute
注意：
       1）在微软提供的说明中，首先是按照测试模式运行，没有给 -execute 参数，因此不会真实执行安装过程，执行完成会提示：因为没有执行标志，文件没有创建，实际运行时注意加上 -execute
       2）安装过程会从Anaconda国外网站下载，速度会超级慢，甚至会失败，可以先从国内镜像站下载好([Anaconda3-4.1.1-Windows-x86_64.exe](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-4.1.1-Windows-x86_64.exe))，并复制到\installCache目录下
