服务器依赖的库有libuv，curl。编译libuv的过程中可能报错。目前收集到的错误有如下以及附上解决方案。
1，错误提示：
```
bash: ./autogen.sh: /bin/sh^M:
```
解决方案：使用
```
dos2unix autogen.sh
```
将文件格式转换一下
如果你的电脑提示没有安装dos2unix，那就安装dos2unix再执行dos2unix autogen.sh。

2，错误提示：
```
./autogen.sh: 1: ./autogen.sh: automake: not found
./autogen.sh: 33: test: Illegal number: 
./autogen.sh: 34: test: Illegal number: 
+ libtoolize --copy
./autogen.sh: 43: ./autogen.sh: libtoolize: not found
```
解决方案：安装automake libtool autoconf这三个玩意。比如Ubuntu系统的话就
```
sudo apt-get install automake libtool autoconf
```
此外，我们代码的编译依赖是使用cmake的，如果没有安装cmake的话，会报错
```
cmake: not found
```
请安装cmake再编译。