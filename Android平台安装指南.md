# Android平台安装指南

对于安卓，我推荐使用termux+proot容器+debiand的方式搭建基本运行环境

我推荐使用[tmoe-linux脚本](https://github.com/foundations/tmoe-linux)完成这一步

另外，如果你的系统在安卓12及以上，你需要关闭Phantom Process Killing,（子进程限制）

通常，在开发者设置中，启用“禁用子进程限制/Disable child process restrictions”即可。

你也可以使用ADB或者root来关闭他
```
root: su -c "settings put global settings_enable_monitor_phantom_procs false"
adb: adb shell "settings put global settings_enable_monitor_phantom_procs false"
```

如果不调整次设置，Android会让OQQWall随着你的termux和proot容器一起升天。

进行完以上操作之后，请回到“快速开始“进行下一步操作。