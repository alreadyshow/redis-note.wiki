1、安装redis  
`sudo apt-get install redis-server`  
2、查看redis是否启动  
`service redis-server status`  
如果没有启动  
`sudo service redis-server start`  
启动之后测试是否正常运行  
`redis-cli `   
出现  `127.0.0.1:6379>` 则说明运行正常  `exit`  退出  
3、下载 redis php7 扩展包  
```
//从git上下载源码包
git clone https://github.com/phpredis/phpredis.git
cd phpredis/
//进入 选择php7 的扩展包
git checkout php7-ipv6
cd ..
//移动php7扩展包到/etc目录下
sudo mv phpredis/ /etc/
```
4、安装  
```angular2html
cd /etc/phpredis/
phpize

//首先看看你的php7配置文件在哪里

which php //查看当前运行的php
whereis php-config  //查看php-config所在位置
***
/usr/bin/php
php-config: /usr/bin/php-config /usr/bin/php-config7.0 /usr/share/man/man1/php-config.1.gz
***

sudo ./configure --with-php-config=/usr/bin/php-config  

sudo make && make install 

```
5、修改配置  
```angular2html
sudo vim /etc/php/7.0/apache2/php.ini

//在最后一行加上
extendsion=redis.so

sudo vim /etc/php/7.0/fpm/php.ini
//在最后一行加上
extendsion=redis.so

```
6、重启服务
```angular2html
service apache2 restart
service php-fpm restart  //如果是php7.0 可以不用写-fpm

```
7、查看phpinfo  
出现如下图所示，就说明你的redis扩展安装完成  
[[images/php7-redis.png]]  
下面就可以尽情的玩耍redis啦  
就这样
