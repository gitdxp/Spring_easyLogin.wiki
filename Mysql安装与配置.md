下载.zip
解压
CMD进入bin（建议在环境变量里创建好MYSQL_HOME，PATH中加入bin目录)
1.mysqld --remove  //删除之前的mysql服务
 在安装根目录下创建 data文件夹，如果有，忽略，再创建一个my.ini配置文件，里面这样写
  [mysql]

# 设置mysql客户端默认字符集

default-character-set=utf-8

[mysqld]

# 设置3306端口

port = 3306

#设置mysql的安装目录

basedir=E:\dxp\software\mysql-8.0.12-winx64

#设置mysql数据库的数据的存放目录

datadir=E:\dxp\\software\mysql-8.0.12-winx64\data

# 允许最大连接数

max_connections=200

# 服务端使用的字符集默认为8比特编码的latinl字符集

character-set-server=utf8

# 创建新表时将使用的默认存储引擎

default-storage-engine=INNODB
2.mysqld --install 
3.mysqld --initialize
  注意：自己这里报错了，原因是my.ini配置文件中 dxp\software  中的\s，变成空格了，，，然后我加了\\soft，才过去
4.net start mysql