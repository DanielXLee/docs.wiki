## Install PHP
TBD
## Install Nginx and Config
安装`nginx`运行命令:
```sudo apt-get install nginx php5-fpm```

配置`nginx`服务

改变`nginx`配置文件的权限
```sudo chmod 777 /etc/nginx/sites-available/default ```

打开配置文件
```vim /etc/nginx/sites-available/default```

找到`location ~ \.php$`的地方，5行取消注释，变成这样：

``` shell
  location ~ \.php$ {  
  #   fastcgi_split_path_info ^(.+\.php)(/.+)$;  
  #   # NOTE: You should have "cgi.fix_pathinfo = 0;" in php.ini  
  #  
  #   # With php5-cgi alone:  
  #   fastcgi_pass 127.0.0.1:9000;  
  #   # With php5-fpm:  
      fastcgi_pass unix:/var/run/php5-fpm.sock;  
      fastcgi_index index.php;  
      include fastcgi_params;  
  }
```
这就成了！

## 扩展
1. 在default文件中，找到
`index index.html index.htm;`
这行，加入成
`index index.html index.htm index.php;`
这就可以用php文件做默认主页

2. 在default文件中，在server{}指示符的 location / {} 指示符内，加入
`autoindex on;`
当文件夹内没有index文件，就会自动索引文件。

3. `server{}`指示符的`root` 行是文件根目录，自行修改就能把那个文件夹作为网站根目录

## 安装`php-gd` 和 `ImageMagick`
1. 如果没有安装`pear`请先执行以下命令安装
`sudo apt-get install php-pear php5-dev`
2. 安装`ImageMagick`
`sudo apt-get install imagemagick libmagickwand-dev`
3. 执行`pecl`安装`imagick`
`sudo pecl install imagick`
4. 创建 imagick.ini
打开`/etc/php5/mods-available/`目录, 创建`imagick.ini`文件
`sudo vim imagick.ini`
写入内容
`extension=imagick.so`
打开目录`/etc/php5/fpm/conf.d/`, 创建软连接
`ln -s ../../mods-available/imagick.ini imagick.ini`
5. 重启`nginx`服务
`sudo service nginx start`


## 上传项目到`nginx`的`html`目录
`# cp [project] /usr/share/nginx/html`