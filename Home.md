# 用VS2015编译usbview的时候遇到的错误如下：

1.WindowsApplicationForDrivers10.0未安装

    项目->属性->配置属性->常规     平台工具集  值改成Visual Studio 2015 (v140)

2.结构体某些参数说找不到

     项目->属性->配置属性->常规      目标平台    值改成windows 10(当前OS Version)

3.error D8016: “/ZI”和“/clr”

     项目->属性->配置属性->C/C++->常规      调试信息格式   值改称无

4.D8016: “/clr”和“/Gm”命令行选项不兼容

     项目->属性->配置属性->C/C++->代码生成     启用最小重新生成  值改称/Gm-

5./DEBUG:FASTLINK

    项目->属性->配置属性->链接器->调试        添加 “/debug: full”链接器开关或者启用下面属性页中的“Generate Full program Database File”配置来选择退出此行为

[VS2015 Update 1 的/DEBUG:FASTLINK选项介绍](https://blogs.msdn.microsoft.com/c/2015/10/30/vs2015-update-1-debugfastlink/)

[/Debug: fastlink使VS”15”中C++的生成周期更快](https://blogs.msdn.microsoft.com/c/2016/12/12/debug-fastlink%E4%BD%BFvs15%E4%B8%ADc%E7%9A%84%E7%94%9F%E6%88%90%E5%91%A8%E6%9C%9F%E6%9B%B4%E5%BF%AB/)

7.can't build due to rc.exe

[Visual Studio can't build due to rc.exe](https://stackoverflow.com/questions/14372706/visual-studio-cant-build-due-to-rc-exe)