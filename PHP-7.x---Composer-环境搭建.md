## PHP 环境下载和安装

[PHP: Downloads](http://www.php.net/downloads.php)

选择对应平台的最新stable版安装即可，JI-Life 兼容目前所有稳定版本的 PHP

使用Linux的用户可以自行按照官网指南进行编译安装

## Composer 配置
本项目中已包含 `composer.phar`，但仍推荐使用官网脚本检查`php.ini`文件以防出错
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```
第二行脚本运行时，检查 `php.ini` 后会开始下载 `composer.phar`，此时若无报错直接 `Ctrl+C` 终止即可停止下载

## PhpStorm 相关配置

打开 `Settings/Languages & Framworks/PHP`，将 `PHP language level` 和 `CLI Interpreter` 设置为你安装的PHP版本

打开 `Settings/Languages & Framworks/PHP/Composer`，检查 `composer.phar` 和 `composer.json` 的路径是否正确

