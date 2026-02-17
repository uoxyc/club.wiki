[Welcome to the eaccelerator wiki!](https://github.com/barionleg/eaccelerator/wiki/Home/)

https://github.com/barionleg/eaccelerator/releases/tag/0.9.6-rc2

its a fork of Dmitry Stogov turckmm-cache

https://www.neowin.net/forum/topic/272030-howto-turckmmcache/

```
[Posted January 16, 2005](https://www.neowin.net/forum/topic/272030-howto-turckmmcache/?do=findComment&comment=585300528)
Compatible with all versions of PHP 4.x.x so far

NOT compatible with PHP 5

Turck MMCache is a free open source PHP accelerator, optimizer, encoder and dynamic content cache for PHP. It increases performance of PHP scripts by caching them in compiled state, so that the overhead of compiling is almost completely eliminated. Also it uses some optimizations to speed up execution of PHP scripts. Turck MMCache typically reduces server load and increases the speed of your PHP code by 1-10 times.

Turck MMCache stores compiled PHP scripts in shared memory and execute code directly from it. It creates locks only for short time while search compiled PHP script in the cache, so one script can be executed simultaneously by several engines. MM shared memory library (http://www.engelschall.com/sw/mm/) was used by Turck MMCache before version 2.3.13 for management of shared memory and locking. Files those can't fit in shared memory are cached on disk only.

Since version 2.3.10, Turck MMCache contains a PHP encoder and loader. You can encode PHP scripts using encoder.php in order to distribute them without sources. Encoded files can be run on any site which runs PHP with Turck MMCache 2.3.10 or above. The sources of encoded scripts can't be restored because they are stored in a compiled form and the encoded version doesn't contain the source. Of course, some internals of the scripts can be restored with different reverse engineering tools (disassemblers, debuggers, etc), but it is not trivial.

Since version 2.3.15, Turck MMCache is compatible with Zend Optimizer's loader. Zend Optimizer must be installed after Turck MMCache in php.ini. If you don't use scripts encoded with Zend Encoder then we do not recommend you install Zend Optimizer with Turck MMCache.

Turck MMCache does not work in CGI mode.

Turck MMCache now BEATS Zend Accelerator and all other PHP accelerators in benchmark tests. So it's currently the BEST PHP accelerator around, even against commercial products, despite being free.

Click here for benchmark tests results:

http://turck-mmcache.sourceforge.net/#bench

The instructions in this How-To is a bit different to the official one, because the directories are a bit different - I couldn't get this to work using the instructions from the site itself.

Follow the instructions and you will uninstall PHPA or ZEND, and replace it with Turck MMCache.

Installation:

Upgrade instructions are the same as installation. Note the lines in red which are different to previous instructions.

1) Login as root in SSH

2) Run the following commands in the following order:

cd /

mkdir mmcache

cd mmcache

wget http://unc.dl.sourceforge.net/sourc...he-2.4.6.tar.gz

tar xvzf turck-mmcache-2.4.6.tar.gz

cd turck-mmcache-2.4.6

export PHP_PREFIX="/usr" (OR export PHP_PREFIX="/usr/local" -depending on where PHP is installed)

$PHP_PREFIX/bin/phpize

./configure --enable-mmcache=shared --with-php-config=$PHP_PREFIX/bin/php-config

make

make install

3) Edit php.ini - usually it's /etc/php.ini or /usr/local/lib/php.ini

Find this:

;Windows Extensions

Above this, comment out the PHPA or ZEND lines if you have them. Replace them with this:

To install as a ZEND extension:

zend_extension="/mmcache/turck-mmcache-2.4.6/modules/mmcache.so"

mmcache.shm_size="16"

mmcache.cache_dir="/tmp/mmcache"

mmcache.enable="1"

mmcache.optimizer="1"

mmcache.check_mtime="1"

mmcache.debug="0

mmcache.filter=""

mmcache.shm_max="0"

mmcache.shm_ttl="0"

mmcache.shm_prune_period="0"

mmcache.shm_only="0"

mmcache.compress="1"

OR to install as a PHP extension:

extension="/mmcache/turck-mmcache-2.4.6/modules/mmcache.so"

mmcache.shm_size="16"

mmcache.cache_dir="/tmp/mmcache"

mmcache.enable="1"

mmcache.optimizer="1"

mmcache.check_mtime="1"

mmcache.debug="0

mmcache.filter=""

mmcache.shm_max="0"

mmcache.shm_ttl="0"

mmcache.shm_prune_period="0"

mmcache.shm_only="0"

mmcache.compress="1"

4) Create the cache directory by doing the following at the command line

mkdir /tmp/mmcache

chmod 0777 /tmp/mmcache

5) Restart Apache

service httpd restart

Done!

Copy the mmcache.php file in the mmcache directory to a directory that is web-accessible, and run it.

You should be able to see a list of cached scripts as well as the above information.

Turck MMCache 2.4.6

MMCache support enabled

Caching Enabled true

Optimizer Enabled true

Memory Size 33,554,392 Bytes

Memory Available 23,737,176 Bytes

Memory Allocated 9,817,216 Bytes

Cached Scripts 110

Removed Scripts 0

Cached Keys 0

[http://www.vbulletin.com/forum/attachment....tachmentid=7291](http://www.vbulletin.com/forum/attachment.php?attachmentid=7291)

ALTERNATIVELY, Copy the following code into a file and save it as a PHP file, and run it:

PHP:

<?php

phpinfo();

?>

You should see the following:

This program makes use of the Zend Scripting Language Engine:

Zend Engine v1.3.0, Copyright © 1998-2002 Zend Technologies with Turck MMCache v2.4.6, Copyright © 2002-2003 TurckSoft, St. Petersburg, by Dmitry Stogov

As well as the info shown above.

NOTE: Each time you upgrade PHP, you need to COMPLETELY REINSTALL MMCACHE BY DELETING THE WHOLE MMCACHE DIRECTORY, AND UNTARRING A NEW MMCACHE DIRECTORY!

*** If that doesn't work:

For those who can't seem to be able to recompile MMCache properly (for whatever reason), they should follow the above installation instructions, and try the following alternative commands:

./configure

make distclean

./configure

make

make install

If you have any problems, PM me.

```

https://www.icewalkers.com/linux/software/520590/Turck-MMCache.html

```
Ускоритель PHP с открытым исходным кодом.Оцените это приложение:Среда, 5 ноября 2003 г.Веб-разработкаPHP
Turck MMCache — это бесплатное программное обеспечение с открытым исходным кодом.[PHP](https://www.icewalkers.com/linux/software/522150/PHP.html)Turck MMCache — это акселератор, оптимизатор, кодировщик и динамический кэш контента для PHP. Он повышает производительность PHP-скриптов, кэшируя их в скомпилированном состоянии, что практически полностью исключает накладные расходы на компиляцию. Кроме того, он использует некоторые оптимизации для ускорения выполнения PHP-скриптов. Turck MMCache обычно снижает нагрузку на сервер и увеличивает скорость вашего PHP-кода в 1-10 раз. Turck MMCache хранит скомпилированные PHP-скрипты в общей памяти и выполняет код непосредственно из неё. Turck MMCache содержит PHP-кодировщик и загрузчик. Вы можете кодировать PHP-скрипты с помощью encoder.php, чтобы распространять их без исходного кода. Закодированные файлы могут запускаться на любом сайте, работающем с PHP, с использованием Turck MMCache 2.3.10 или выше. Исходный код закодированных скриптов не может быть восстановлен, поскольку они хранятся в скомпилированном виде, а закодированная версия не содержит исходного кода. Конечно, некоторые внутренние механизмы скриптов можно восстановить с помощью различных инструментов обратного проектирования (дизассемблеров, отладчиков и т. д.), но это нетривиальная задача.

```

https://sourceforge.net/projects/turck-mmcache/



