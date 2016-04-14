Alliance Market needs a database. Create one in mysql. Default name is `alliance_market`:

    mysql -u root -ppassword
    create database alliance_market;
    exit;

To clone the repo, install packages:

    sudo apt-get install mercurial meld

Change to the web folder:

    cd /var/www

Now clone the repo

    sudo hg clone https://bitbucket.org/krojew/evernus-alliance-market

Make cache and log directories

    sudo mkdir evernus-alliance-market/app/cache
    sudo mkdir evernus-alliance-market/app/logs
    sudo chmod -R 777 evernus-alliance-market/app/cache
    sudo chmod -R 777 evernus-alliance-market/app/logs

Change ownership to apache

    sudo chown -R www-data:www-data evernus-alliance-market

Enter

    cd evernus-alliance-market

Set environment variable

    export SYMFONY_ENV=prod

Copy configuration

    sudo cp app/config/parameters.yml.dist  app/config/parameters.yml

Edit, changing the following:
 - `database_name` to `alliance_market`
 - `database_user` to your MySQL user (usually `allianceserver`)
 - `database_password` to your MySQL user password
 - email settings, eg gmail

Edit `app/config/config.yml` and add the following:

    services:
        fos_user.doctrine_registry:
            alias: doctrine

Download composer:

    sudo php -r "readfile('https://getcomposer.org/installer');" > composer-setup.php
    sudo php -r "if (hash('SHA384', file_get_contents('composer-setup.php')) === '7228c001f88bee97506740ef0888240bd8a760b046ee16db8f4095c0d8d525f2367663f22a46b48d072c816e7fe19959') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
    sudo php composer-setup.php
    sudo php -r "unlink('composer-setup.php');"

Install composer [as per these instructions.](https://getcomposer.org/download/)

Update dependencies.

    sudo php composer.phar update --no-dev --optimize-autoloader

Prepare the cache:

    sudo php app/console cache:clear --env=prod --no-debug

Once again, set cache permissions:

    sudo chown -R www-data:www-data app/

Dump assets:

    php app/console assetic:dump --env=prod --no-debug

Install SDE:

    php app/console evernus:update:sde

Create DB entries

    php app/console doctrine:schema:update --force

Edit your apache config. Add the following:

    Alias /market/ /var/www/evernus-alliance-market/

    <Directory "/var/www/evernus-alliance-market">
        DirectoryIndex app.php
        Require all granted
        AllowOverride all
    </Directory>

Add a user account through auth, then make it a superuser:

    php app/console fos:user:promote your_username --super