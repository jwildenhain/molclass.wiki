# php.ini required changes to handle large models
 memory_limit = 512M
 upload_max_filesize = 32M
 post_max_size = 32M

PhpMyAdmin requirements using PHP 7
 sudo apt-get install php-mbstring php-gettext

# apache 2 required changes


# mysql server settings
 max_heap_table_size=64M
 skip-networking=0
 skip-bind-address
 secure-file-priv = ""
