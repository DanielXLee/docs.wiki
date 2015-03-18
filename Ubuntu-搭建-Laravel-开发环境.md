

标签（空格分隔）： Laravel Ubuntu ENV

---
安装常用工具
```
sudo apt-get install vim
```

安装配置`composer`
```
sudo apt-get install curl
sudo apt-get install php5-cli
curl -sS https://getcomposer.org/installer | php -- --filename=composer
sudo mv composer /usr/local/bin/
```
安装`laravel`
```
# 安装laravel
composer global require "laravel/installer=~1.1"
# 设置laravel环境变量
echo "PATH=$HOME/.composer/vendor/bin:$PATH" >> .profile 
source .profile 
```
安装`mysql`
```
# 安装过程需要设置root用户密码
sudo apt-get install mysql-server
```

安装`php5`扩展包
```
# 检查扩展包是否已安装
dpkg --get-selections | grep php5-mcrypt
# 安装扩展包
sudo apt-get install php5-mcrypt
# 启用扩展包
sudo php5enmod mcrypt
```

安装`php5-mysql`驱动
```
# 检查驱动是否已安装
dpkg --get-selections | grep php5-mysql
# 安装驱动
sudo apt-get install php5-mysql
```

登陆并创建数据库
```
# 使用root用户登陆mysql
mysql -uroot -pletmein 
# 创建业务数据库
create database hairsalon;
```

配置快速访问数据库连接
增加下列行在~/.bashrc 文件
```
alias db='mysql -uroot -pletmein -Dhairsalon'
source .bashrc 
```





