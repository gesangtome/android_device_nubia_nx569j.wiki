## 怎么使用这个库编译出完整的Android系统？

首先你需要下载一份Android源码，然后使用git克隆这个库到源码的device目录下

在终端输入命令：
<br>source. /build/envsetup.sh</br>
<br>lunch sm_nx569j-userdebug</br>
<br>brunch sm_nx569j-userdebug</br>
当完成编译后，会在out/下生成所需要的Update.zip

## 关于Android系统语言的问题

在CM/LINEAGE/MOKEE中，默认是编译出国际语言的ROM，但是在SUDAMOD中，提供了一个宏，用于设置自定义的语言
在这个库中，我已经设置需要的语言为：
Chinese - The People's Republic of China
English - The United States of America
Russia - The Russian federation
Spanish - The kingdom of Spain

如果有需要的话，你可以添加你需要的语言
具体请看：https://github.com/gesangtome/android_device_nubia_z17mini/commit/f253dc1b437765a8098dc0d647300b234091e63d