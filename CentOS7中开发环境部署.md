# CentOS7中开发环境部署

[TOC]

注明:本次安装的系统为centos7最小系统版本

## 1. 在centos7中安装mysql57

参考文献:https://www.cnblogs.com/huchong/p/9152117.html
	   https://blog.csdn.net/zyw_java/article/details/70949596

第一点必须要了解的就是要确定安装地址,我安装的地址为/home/data
同时确定Linux内部地址之后,使用**wget**之后确定相应的.rpn后缀的一个地址指向包,之后进行sudo

#### **1.源操作**

```
wget http://repo.mysql.com/mysql57-community-release-el7-9.noarch.rpm
sudo rpm -ivh mysql57-community-release-el7-9.noarch.rpm
```

#### **2. 更新软件包**

使用此处的命令使得centos7获取相应的源来进行更新的操作

```
yum check-update
yum update
```

使用以上命令进行yum源的更新使得所有的软件成为最新版本

#### **3.正式安装mysql流程**

```
yum install mysql mysql-server
或者是任意一种的mysql所需要的源文件就可以了
ps:此处的下载可能需要进行相应的访问外网权限
```

下载完成之后即可完成之后的配置活动

#### **4. 给root用户初始密码的创建**

出现了找不到mysql.sock内容无法通过相应的mysql -uroot -p进行登录但是只能是通过内部的自指向的ip地址来进行访问尝试方法失败之后,现在重装大法好(2019.11.04).

 

​	**猜测错误:**

   	1. 装软件的时候使用的是GUI系统,可能有防火墙阻止了安装相应的对应内容例如对本机的一种访问限制,无法建立相应的mysql.sock的文件.所以导致无法找到相应的文件来进行tcp的加载

             	2. 另外一种情况是可能是由于相应的php文件不相同

##### 4.1 通过Linux命令来获取启动后的mysql的初始密码(完全是随机码)

```
 grep 'temporary password' /var/log/mysqld.log
 #获取初始密码的指令
```

​	使用初始密码登录后立刻进行更改密码

ps:若在mysql没启动的情况下需要执行以下几段语句进行对mysql状态的检测

```
systemctl stop|start|restart|status mysql
停止|开启|重启|状态
```

此处是centos7以上版本的相应的正确语句
在centos7以下的是以下语句,同时这种语句在centos7后期版本中可以进行重定向到上述语句

```
service mysqld stop|start|restart|status
停止|开启|重启|状态
```

后期维护版本无此问题

##### 4.2 修改原始密码

```
# mysql -uroot -p
输入密码后可以完成登录
```

登录后必须更改原始密码

```
ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';
此处在mysql后期版本中无法修改会出现错误
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```

**原因:**密码不符合mysql规定的密码复杂度&长度参数不满足

**解决方法:**

 1. 修改 validate_password_policy参数的值

    ```
    mysql>set global validate_password_policy=0;
    #一定记住mysql中要有最后结尾的分号
    
    ```

    2. 修改密码长度

    ```
    mysql> set global validate_password_length=1;
    
    ```

    3. 重复原始的更改密码操作

    ```
    　mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';
    
    ```

    **此处依旧建议可以增加相应的密码复杂度,但是长度可以适当放低**

#### **5. 远程连接到本地的数据库操作软件中**

##### 5.1 首先在mysql中开放授权其他机器连接

```
GRANT ALL PRIVILEGES ON *.*(权限表) TO 'root(此处是开放哪一个用户)'@'%'(表中的数据) IDENTIFIED BY '(此处放远程访问的密码)youpassword' WITH GRANT OPTION;
此句进行修改开放用户名和开放的权限
FLUSH  PRIVILEGES;
进行刷新权限,相当于事务提交

```

但是一般不是推荐使用此种方法,可以新创建一个对外的用户,同时开启权限,使得其能够访问.

##### 5.2 卸载原有防火墙,开放对应的访问端口

使用以上的手法之后,依旧无法进行对应的访问情况,也就是datagrip&Navicat无法进行访问对应数据库

经过查询谷歌,做以下操作

​	 https://www.cnblogs.com/kenshinobiy/p/7645871.html 

[开放centos7端口访问权限]: https://blog.csdn.net/kunga0814/article/details/74369285

完成以后即可通过相应的数据进行访问

**修改完运行不报错，但是客户端连入时报错，还需要将my.cnf中的client 里的socket设置成和mysqld里的一样 **

## 2centos7中卸载mysql

重装情况下

**yum方式**

```
查看是否安装过mysql
yum list installed mysql*

```

只要装过会显示如下数据

![](C:\Users\ASpir\Desktop\日常学习工作\p\1.png)

**yum卸载**

根据上述列表的名字(其实基本上只需要一个,其他四个是互相依赖的关系)

```
yum remove mysql-community-client mysql-community-common mysql-community-libs mysql-community-libs-compat mysql-community-server mysql57-community-release
清理上述的list中的内容
rm -rf /var/lib/mysql
清理对应的mysql文件
rm /etc/my.cnf
清理配置文件

```

**rpm查看安装**

```
rpm -qa | grep -i mysql

```

**rpm卸载**

卸载对应rpm内容

```
rpm -e mysql57-community-release-el7-9.noarch
rpm -e mysql-community-server-5.7.17-1.el7.x86_64
rpm -e mysql-community-libs-5.7.17-1.el7.x86_64
rpm -e mysql-community-libs-compat-5.7.17-1.el7.x86_64
rpm -e mysql-community-common-5.7.17-1.el7.x86_64
rpm -e mysql-community-client-5.7.17-1.el7.x86_64
cd /var/lib/  
rm -rf mysql/

```

**清楚余项**

```
whereis mysql
#查找对应所有名字为MySQL的文件
mysql: /usr/bin/mysql /usr/lib64/mysql /usr/local/mysql /usr/share/mysql /usr/share/man/man1/mysql.1.gz
#查找到的文件(此处只是一个类似的)
#删除上面的文件夹
rm -rf /usr/bin/mysql
​````
​```
将所有的mysql文件删除(但是有一个文件就是装rpm源的算了算了)

```

**删除配置**

```
rm –rf /usr/my.cnf
rm -rf /root/.mysql_sercret

```

**剩余配置检查**

```
chkconfig --list | grep -i mysql
chkconfig --del mysqld

```

根据上述表格删除对应的mysqld