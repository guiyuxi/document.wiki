##  部署条件：jenkins master > Mac 一台  + jenkins slave > Windows一台（负责浏览器部分）网络环境：同一个子网中、
###  1.在Mac中下载jenkins（https://jenkins.io/）和jdk，安装完成后按照默认设置安装全部插件；


### 2.访问http://localhost:8080 访问jenkins登陆；


### 3.配置子节点服务器（Windows）具体步骤参见http://www.cnblogs.com/EasonJim/p/6054436.html


### 4.子节点服务器（Windows）下新建远程工作目录 C:\wwwroot\jenkins（jenkins构建任务的时候会将最新代码pull到该目录下）
 

## 新建项目设置：
### 1.新建项目后general中选择 【restrict where this project can run】>slave（即在节点机运行代码）

  
### 2.源码管理中添加git地址（http格式）和git的key（username&password格式）


### 3.构建触发器选择build periodcally H/15 * * * *（代表每十五分钟构建一次）


### 4.构建目录选择execute Windows batch command （Windows选择这个，linux选择execute shell）例如远程目录为C:\wwwroot\jenkins\test.py，格式如下：C：>>>    cd  C:\wwwroot\jenkins  >>> python test.py

 
### 5. 邮件设置具体邮箱设置参见：https://www.cnblogs.com/zz0412/p/jenkins_jj_01.html

## 常见问题：
### 1.在mac中安装jenkins服务，在mac中安装浏览器和驱动报错geckodriver需要添加到path（不能在本机调用本机驱动）


### 2.运行代码报错<ImportError: No module named project.web_bsd_plan.config.Excelconstants>（要在主文件引入模块路径）


### 3.jenkins中的 Console Output中文都是乱码（需要修改节点机编码方式）具体步骤参见：http://blog.csdn.net/qq_30353203/article/details/73920086


### 4.git代码不能正常更新到指定目录（添加git秘钥方式选择username with password，不要勾选其他选项）


### 5.立即构建报错<java.io.IOException: CreateProcess error=2, 系统找不到指定的文件> (Windows中的salve agent服务断开了)


### 6.报错FATAL: Could not checkout 6927419723b53db433b0340d95aa13dac2384bbc（节点机中Firefox浏览器的 geckodriver.exe程序占用了geckodriver.log文件使其不能被正常清空和写入数据导致失败，切换至任务管理器将.exe程序结束即可）

### 7.报错message：newSession（节点机中Firefox版本过新导致）

