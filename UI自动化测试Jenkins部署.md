# 部署条件：jenkins master > Mac 一台  + jenkins slave > Windows一台（负责浏览器部分）网络环境：同一个子网中、
##  1.在Mac中下载jenkins（https://jenkins.io/）和jdk，安装完成后按照默认设置安装全部插件；


 2.访问http://localhost:8080 访问jenkins登陆；


 3.配置子节点服务器（Windows）具体步骤参见http://www.cnblogs.com/EasonJim/p/6054436.html


 4.子节点服务器（Windows）下新建远程工作目录 C:\wwwroot\jenkins（jenkins构建任务的时候会将最新代码pull到该目录下）
 