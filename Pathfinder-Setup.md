# Install 

Navigate to your desired install location and  git clone  the repo: 

    git clone https://github.com/exodus4d/pathfinder.git



### Set permissions 

It is absolutely necessary to add the folders  /logs  and  /tmp/cache  on the server (even if both are empty)! They are used for logging and temporary caching. These folders need  write  permission. Set them to  0766 . If write permission is not set correctly, you will get a  HTTP ERROR - 5xx !

    sudo chmod -R 766 /yourpathtopathfinder/logs

if the  ./temp/cache doesn't exist create it

    sudo mkdir /yourpathtopathfinder/temp/cache

now set its permissions

    sudo chmod -R 766 /yourpathtopathfinder/temp/cache


### Server settings

In your `pathfinder` directory there are two `.htaccess` files.
You Must Choose One! If your using Https then do nothing! if not rename `.htaccess_HTTP` to `.htaccess`

### Apache Configuration
The best way to have this is to setup a subdomain on your server.

Use this configuration file 

[Pathfinder.conf](http://pastebin.com/8qgvZaKc)

### NOTE: see the apache configuration guide on how to enable this site configuration.

### Configuration (*.ini) files 

Find these files in `pathfinder/app/config`

    config.ini Framework config (DO NOT CHANGE) 
    environment.ini Database/SMTP config (please update!) 
    pathfinder.ini Pathfinder config
    cron.ini Cronjob config
    requirements.ini Requirements (DO NOT CHANGE) 
    routes.ini Routes config (DO NOT CHANGE) 


The default configuration should be fine in most cases. Edit all values with caution!

The pathfinder.ini and environment.ini files is the most important here. 
Here are some config options of note:

    pathfinder.ini
      BASE  is the full filesystem path to the application root on your server
      URL  Is the URL to your app (without a trailing slash).

    environment.ini
      SERVER  Change the default value from  DEVELOP to  PRODUCTION  on your server
      DEBUG  Set the level of debugging (1,2 or 3) (check  /logs  for a more detail backtrace information) 
      DB_DNS ,  DB_NAME ,  DB_USER ,  DB_PASS  This sets your DB connection information 
      SMTP_*  These are used to send out emails, you will need an SMTP server login to make this work. (not required)

### Database Setup goto pathfinder.yourdomain.com/setup and see below
    [Database setup](https://github.com/exodus4d/pathfinder/wiki/Database)

### [Cron Jobs](https://github.com/exodus4d/pathfinder/wiki/Cronjob)

### Auth Setup
in your `settings.py` file
set the `PATHFINDER_URL`
set the `pathfinder` Database info
enable the service for members and or blues


This is a brief setup of the pathfinder integration it may not include everything!