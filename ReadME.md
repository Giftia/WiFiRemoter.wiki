# 烧录说明
## 首先进行以下操作进行烧录准备。
1.	打开烧录软件文件夹，双击安装arduino-1.8.8-windows.exe；
2.	将hardware文件夹复制至C:\Users\用户名\Documents\Arduino目录下；
3.	安装完毕后桌面双击Arduino快捷方式，启动Arduino；
4.	点击菜单栏的文件——首选项，在附加开发板管理器网址中输入http://x.iaoye.xin/package_esp8266com_index.json;
5.	点击菜单栏的工具——开发板——开发板管理器，等待下载平台索引完成；
6.	确认菜单栏的工具——开发板中有“WiFi_Kit_8”选项，并将其选中；
7.	关闭Arduino；
8.	双击打开index文件夹内的index.ino，烧录准备完成。

## 以上准备步骤完成后，进行以下操作以对单块WiFi kit 8（以下简称WiFi板）进行出厂化设置。
1.	使用具有数据读写功能的优质Micro USB数据线连接电脑和WiFi板；
2.	点击上传按钮；
3.	等待刷写完成显示finish，拔下WiFi板即可；
4.	连接下一块WiFi板，重复2到3步。
### 注：不能同时插多个WiFi板进行烧录，只能一块一块来。若烧录失败，请更换质量好的Micro USB数据线。若多次下载平台索引失败，请更换网络环境。
