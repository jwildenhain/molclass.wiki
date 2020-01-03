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

# Java

CLASSPATH=$CLASSPATH:MolClass.jar:./lib/*
  JAVA_HOME=/usr/local/java/jdk1.7.0_40
  PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/java/jdk1.7.0_40/jre/lib/amd64/server/
  export JAVA_HOME
  export PATH
  export CLASSPATH
