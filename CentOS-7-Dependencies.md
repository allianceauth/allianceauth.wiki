# OS
Runs on Centos 7

### Add The EPEL Repository
    yum --enablerepo=extras install epel-release
    yum update

# Core

### Python
    python python-devel MySQL-python python-setuptools  mysql-connector-python python-pip

### PHP
    php php-gd php-mysqlnd php-intl php-pear ImageMagick php-imap php-mcrypt php-memcache php-pspell php-recode php-snmp php-pdo php-tidy php-xmlrpc 

### MySQL
    mariadb-server mariadb-devel mariadb

### Utilities
    screen gcc unzip git rabbitmq-server curl nano

# Optional
### for hosting Openfire
    java libstdc++.i686

### Apache - for displaying web content
    httpd mod_wsgi