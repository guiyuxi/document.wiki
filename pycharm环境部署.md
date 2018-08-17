## 在Mac中部署pycharm环境（由于Mac中自带python2.7.10版本，所以不续单独下载；）
### 1.在Mac中下载pycharm2016.02版本 （下载地址http://www.jetbrains.com/pycharm/download/#section=windows ）；
### 2.在终端中使用命令安装包管理工具brew（命令：/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"）；
### 3.打开pycharm，选择perferences>project interpreter>输入pip9.0.1进行安装；
### 4.同步骤3，在pycharm中安装selenium3.14.0,request,xlrd等所需包文件；
### 5.如果自动化测试需要唤起浏览器，则需要安装geckodriver（命令行：brew install geckodriver）；
