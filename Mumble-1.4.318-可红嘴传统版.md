基于Mumble 1.4.287 的订制版，可红嘴。修改后的版本号为 1.4.318 。

（ 在某些机器上如果这个版本无法打开，可以用官方的 1.4.287 版本：https://github.com/mumble-voip/mumble/releases/download/v1.4.287/mumble_client-1.4.287.x64.msi  ）

如果你已经安装了更高的版本，可能需要卸载新的版本再安装这个版本。如果你已经安装的是更低的版本，可以直接升级。

下载地址：
https://github.com/ganjingdemo/mumble_1_4/releases/tag/1.4.318

正体中文：https://github.com/ganjingdemo/mumble_1_4/releases/download/1.4.318/mumble_client-1.4.318-x64-zh-TW.msi

简体中文：https://github.com/ganjingdemo/mumble_1_4/releases/download/1.4.318/mumble_client-1.4.318-x64-zh-CN.msi

英文：https://github.com/ganjingdemo/mumble_1_4/releases/download/1.4.318/mumble_client-1.4.318-x64-us-EN.msi

## 1、提供更多的正体中文的翻译:

![image](https://github.com/user-attachments/assets/fd9f55de-6212-45be-81d1-6d4c7006a226)
![image](https://github.com/user-attachments/assets/9c8861f1-f162-40bb-828d-3ae5b9eef483)

## 2、支持传统的红嘴:
![image](https://github.com/user-attachments/assets/19221195-c845-477c-9b01-1658e641bdda)

布景主题设为 “Classic - Lite” 就可以有传统的红嘴。

## 3、支持更多的主题 (SimHei以及 Semibold 可以使界面的字体更清晰）：
![image](https://github.com/user-attachments/assets/161ed63f-f7c7-4134-9395-3a35553c6c93)

## 4、修复有时频道会自动展开造成自己的名字上下跳动的问题。

![image](https://github.com/user-attachments/assets/9cedab80-f409-474a-9069-04724c7b504c)

当展开频道的选项是“仅有用户时”， 如果有用户新加入一个频道，Mumble 1.4.287 会自动展开那个频道，这样会把自己的用户名字往后推，不容易找到。版本 1.4.318 修复了这个问题。

防止自己的名字上下跳动的方法：

（1）用订制的版本（比如 1.4.318）

（2）把在自己之前的频道折叠起来（除了自己所在的频道以及上级频道）

折叠频道的方法：点击频道前面的向下的箭头，箭头会变成向右，表示频道已经折叠了。

![image](https://github.com/user-attachments/assets/f4f70bfd-23ae-413e-8e09-4ad02d9f5e23)

展开频道的方法：点击频道前面的向右的箭头，箭头会变成向下，表示频道已经展开了。

![image](https://github.com/user-attachments/assets/a6500864-b336-450e-8438-681a297a766f)

特别是那种人多的频道，如果你不在里面的话，折叠起来可以防止自己用户名的上下跳动。折叠时，优先折叠最上层的频道（除了自己所在的频道以及上级频道），这样要折叠的次数最少。

（3）不要选“用户显示在频道上方”。

![image](https://github.com/user-attachments/assets/1c40d27d-2b9e-444a-b8b8-b37cbae5a13a)

如果你是高级用户，自己会打开相应的频道的话，那选“频道展开”为“无”更方便。但是很多用户不知道如何打开相应的频道，所以一般用户还是把展开频道的选项设成“仅有用户”比较合适。

![image](https://github.com/user-attachments/assets/32df4c56-e5d6-4246-9d48-87b3fcb0f400)



## 5、支持自动保存频道的消息
这个功能默认是关闭的。要开启的话，需要在 mumble.exe 运行目录下新建一个名字为 mubmle.exe.enable_log 的文件或者目录。

日志会放在 %APPDATA%\Mumble\log （如果不是安装版本的，日志会存在当前目录）。

![image](https://github.com/user-attachments/assets/5389e525-0770-4a50-8a02-a0dd7e5be3ac)

