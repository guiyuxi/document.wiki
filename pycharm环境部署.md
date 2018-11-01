## 在Mac中部署pycharm环境（由于Mac中自带python2.7.10版本，所以不续单独下载；）
### 1.在Mac中下载pycharm2016.02版本 （下载地址http://www.jetbrains.com/pycharm/download/#section=windows ）；
### 2.在终端中使用命令安装包管理工具brew（命令：/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"）；
### 3.打开pycharm，选择perferences>project interpreter>输入pip9.0.1进行安装；
### 4.同步骤3，在pycharm中安装selenium3.14.0,request,xlrd等所需包文件；
### 5.如果自动化测试需要唤起浏览器，则需要安装geckodriver（命令行：brew install geckodriver）；
### 6.import MySQLdb时报错无法找到 libmysqlclient.18.dylib 的问题，解决方法： 在 stackoverflow 上找到一个解决方案，最终问题得到解决，如下：

　　http://stackoverflow.com/questions/6383310/python-mysqldb-library-not-loaded-libmysqlclient-18-dylib

 

    

My preferred method is to actually fix the library rather than playing with environment variables that may or may not actually be in scope depending on how the application is run. This is actually a fairly simple process.

First, look at the error output to see where the offending python module is located:

ImportError: dlopen(/Library/Python/2.7/site-packages/_mysql.so, 2): Library not loaded: libmysqlclient.18.dylib Referenced from: /Library/Python/2.7/site-packages/_mysql.so Reason: image not found

Okay, so the offending file is /Library/Python/2.7/site-packages/_mysql.so

Next, figure out where _mysql.so thinks it should find libmysqlclient.18.dylib:

% otool -L /Library/Python/2.7/site-packages/_mysql.so
/Library/Python/2.7/site-packages/_mysql.so:
    libmysqlclient.18.dylib (compatibility version 18.0.0, current version 18.0.0)
    /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
So, it‘s looking for libmysqlclient.18.dylib with no path information, let‘s fix that:

% sudo install_name_tool -change libmysqlclient.18.dylib /usr/local/mysql/lib/libmysqlclient.18.dylib /Library/Python/2.7/site-packages/_mysql.so
Now _mysql.so knows the full path to the library and everything works, regardless of environment variables.

% otool -L /Library/Python/2.7/site-packages/_mysql.so                                                                                           
/Library/Python/2.7/site-packages/_mysql.so:
    /usr/local/mysql/lib/libmysqlclient.18.dylib (compatibility version 18.0.0, current version 18.0.0)
    /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 169.3.0)
