切换证书可以通过备份当前证书并导入或者生成一个新的证书来实现。但步骤较多。可以用一个辅助程序来简化操作。

操作前请用证书向导备份当前证书。

![image](https://github.com/user-attachments/assets/588fdeb5-2fc7-4ff9-a7ee-1c2d5c75e5a2)

先读取证书，然后打开数据目录，然后改证书名 mumble_cer.tmp --> mumble_cer1.dat

再导入另一个证书（或者新建一个证书），然后再读取证书，然后打开数据目录，然后改证书名 mumble_cer.tmp --> mumble_cer2.dat

这样就可以切换两个证书了。读取证书和切换证书都必须在 Mumble 关闭时才可以操作。

对于认证过的用户来说，切换不同的证书可以得到不同的 Mumble 登录名。

下载地址：https://drive.google.com/drive/folders/1WJ1wvpqYEdVTU-B-MHBgvlF862PkZKbE

直接下载地址（64位）： https://drive.google.com/file/d/1sI4rwj70OaeUrmSgZxsoKrUS6lLHW_zH