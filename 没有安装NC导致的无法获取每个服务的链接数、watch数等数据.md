taokeeper需要通过nc获取网络信息。可以通过netcat.sourceforge.net 下载编译安装nc，下面是nc安装步骤：

1.下载nc源代码

`wget http://downloads.sourceforge.net/project/netcat/netcat/0.7.1/netcat-0.7.1.tar.gz?r=&ts=1392084549&use_mirror=nchc`

2.解压

`tar -zxvf netcat-0.7.1.tar.gz`

3.编译nc源代码

`cd netcat-0.7.1`

`./configure`

`make`

`make install`

4.运行如下命令测试

`nc -l 1234`

这个命令会绑定1234这个端口，通过netstat确认

`netstat -antp | grep 1234`

`tcp        0      0 0.0.0.0:1234            0.0.0.0:*               LISTEN      27947/nc `

如果netstat能看上如上信息，恭喜你，nc安装成功！

感谢[jiangyunpeng](https://github.com/jiangyunpeng)对文档的整理。