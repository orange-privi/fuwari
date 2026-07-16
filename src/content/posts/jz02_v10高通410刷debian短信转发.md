---
title: jz02_v10高通410刷debian短信转发.md
published: 2026-07-16
description: 高通410刷debian短信转发
image: ""
tags: []
category: ""
draft: false
lang: ""
---
> 并非纯小白教程，仅供参考！
> 
> 需要用到的工具及短信转发启动文件下载链接：
> 
> 链接：[https://www.123865.com/s/Go0lVv-flUph?pwd=lD9U#](https://www.123865.com/s/Go0lVv-flUph?pwd=lD9U#)      提取码：lD9U

### 一、备份

插入电脑，右击开始按钮，打开设备管理器，注意到有端口9091设备，大约维持几分钟，后面就没有了 ![image-20251014141913981](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324052-1565975404.png)

按下`win + R` 键，输入cmd，打开终端

输入adb devices, 查看adb 设备列表 ![image-20251014144352389](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324149-416456457.png)

以上工作检查完，使用miko工具，开始备份全量bin包，

终端输入adb reboot edl，启动到9008模式，没有输出就是成功了， ![image-20251014142232222](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324229-411989846.png)

此时设备管理器出现9008端口设备： ![image-20251014144410713](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324058-1188492026.png)

打卡miko软件，按如下顺序依次点击 ![image-20251015111232761](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324330-2049774212.png)

选择保存路径和输入文件名后，开始备份，进度100%时，即备份完成，后续恢复可以使用miko读bin文件恢复：

恢复原系统：

![image-20251014150059750](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324048-685140277.png)

若FAIL 则重新拔插设备，进入9008

![image-20251014145908249](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324112-1919241729.png)

### 二、刷入debian

#### ~~方式一：刷入我的全量miko包，此方式不读卡！！！~~

![image-20251014150212636](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324346-989803594.png)

#### 方式二：

##### 1、刷入纸盒aboot：

wifi进入9008后

打开Qualcomm Premium Tool V2.4

load所有分区 ![image-20251015111835296](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324687-1553975507.png)

备份modem分区： ![image-20251014152132709](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324312-126998048.png)

刷入aboot

![image-20251015111342522](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324325-2060670151.png) ![image-20251015151946115](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324673-1868790972.png)

关闭软件，打开QPST Service Programming

拔插设备，插入，qpst显示有高通设备（9091端口），连接， ![image-20251015111520201](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324242-539546819.png)

![image-20251015111616639](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324265-1830073063.png) ![image-20251015111850008](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324295-1849451516.png)

基带配置完成，关闭软件，打开设备后台，在web页里面切外置卡槽，密码UFIadmin88888

##### 2、刷入debian13

powershell命令行输入`adb reboot bootloader`进入fastboot模式

点击一键刷入debian ![image-20251015111911939](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324110-939486197.png)

成功：

![image-20251015151838722](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324315-1383485593.png)

##### 3、刷入基带

将上一步备份的`modem1`、`modem2`放入modem文件（不放入则使用我备份的基带-jz02_v10）

完成后一键刷入基带文件

![image-20251015164008693](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324135-823306005.png)

登录设备

ssh root@10.42.0.1 密码1313144

禁用SIM卡切换：

systemctl disable openstick-sim-changer.service

运行`./DbusSmsForward` ,设置短信转发 ![image-20251015151913532](https://img2024.cnblogs.com/blog/3063058/202510/3063058-20251016112324274-1199072966.png)

短信转发：

[https://github.com/lkiuyu/DbusSmsForward](https://github.com/lkiuyu/DbusSmsForward)