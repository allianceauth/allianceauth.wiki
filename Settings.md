# Overview

The `alliance_auth/settings.py` file is used to pass settings to the django app needed to run.

### Words of Warning

Certain fields are quite sensitive to leading `http://` and trailing `/` - if you see these present in the default text, be sure to include them in your values.

Every variable value is opened and closed with a single apostrophe `'` - please do not include these in your values or it will break things. If you absolutely must, replace them at the opening and closing of the value with double quotes `"`.

Certain variables are booleans, and come in a form that looks like this:

    MEMBER_CORP_GROUPS = 'True' == os.environ.get('AA_MEMBER_CORP_GROUPS', 'True')

They're handled as strings because when settings are exported from shell commands (eg `export AA_MEMBER_CORP_GROUPS False`) they're interpreted as strings, so a string comparison is done.

When changing these booleans, edit the setting within the brackets (eg `('AA_MEMBER_CORP_GROUPS', 'True')` vs `('AA_MEMBER_CORP_GROUPS', 'False')`) and not the `True` earlier in the statement. Otherwise this can behave backwards - ` `False` could be interpreted as `True`.

# Fields to Modify

### Required
 - [SECRET_KEY](#secret_key)
   - Use [this tool](http://www.miniwebtool.com/django-secret-key-generator/) to generate a key on initial install
 - [DEBUG](#debug)
   - If issues are encountered, set this to `True` to view a more detailed error report, otherwise set `False`
 - [ALLOWED_HOSTS](#allowed_hosts)
   - Should include localhost `127.0.0.1` and `yourdomain.com`
 - [DATABASES](#databases)
   - Fill out the database names and user credentials to manage the databases
 - [TEMPLATE_DIRS](#tempalte_dirs)
   - Add the absolute path to the `customization/templates` and `stock/templates` folders
     - eg `'/home/allianceserver/allianceauth/customization/templates'`
 - [STATICFILES_DIRS](#staticfiles_dirs)
   - Add the absolute path to the `customization/static` and `stock/static` folders
     - eg `'/home/allianceserver/allianceauth/customization/static'`
 - [STATIC_ROOT](#static_root)
   - Set to the absolute path to the `static` folder
     - eg `'/home/allianceserver/allianceauth/static/'`
 - [IS_CORP](#is_corp)
   - Set to `True` to run in corp mode, or `False` to run in alliance mode
 - [DOMAIN](#domain)
   - Set to the domain name AllianceAuth will be accessible under
 - [EMAIL_HOST_USER](#email_host_user)
   - Username to send emails from. If gmail account, the full gmail address.
 - [EMAIL_HOST_PASSWORD](#email_host_password)
   - Password for the email user.
 - [CORP_ID](#corp_id)
   - If running in corp mode, set to the corp ID of the owning corp.
 - [CORP_NAME](#corp_name)
   - If running in corp mode, set to the name of the owning corp.
 - [ALLIANCE_ID](#alliance_id)
   - If running in alliance mode, set to the alliance ID of the owning alliance.
 - [ALLIANCE_NAME](#alliance_name)
   - If running in alliance mode, set to the name of the owning alliance.
 - [MEMBER_API_MASK](#member_api_mask)
   - Set the minimum access mask for member API keys.
 - [MEMBER_API_ACCOUNT](#member_api_account)
   - Set to `True` to require member API keys be account keys.
 - [BLUE_API_MASK](#blue_api_mask)
   - Set the minimum access mask for blue API keys.
 - [BLUE_API_ACCOUNT](#blue_api_account)
   - Set to `True` to require blue API keys be account keys.

## Services
### Member Services
After installing services, enable specific services for members by setting the following to `True`
- [ENABLE_AUTH_FORUM](#enable_auth_forum)
- [ENABLE_AUTH_JABBER](#enable_auth_jabber)
- [ENABLE_AUTH_MUMBLE](#enable_auth_mumble)
- [ENABLE_AUTH_IPBOARD](#enable_auth_ipboard)
- [ENABLE_AUTH_TEAMSPEAK3](#enable_auth_teamspeak3)
- [ENABLE_AUTH_DISCORD](#enable_auth_discord)

### Blue Services
After installing services, enable specific services for blues by setting the following to `True`
- [ENABLE_BLUE_FORUM](#enable_blue_forum)
- [ENABLE_BLUE_JABBER](#enable_blue_jabber)
- [ENABLE_BLUE_MUMBLE](#enable_blue_mumble)
- [ENABLE_BLUE_IPBOARD](#enable_blue_ipboard)
- [ENABLE_BLUE_TEAMSPEAK3](#enable_blue_teamspeak3)
- [ENABLE_BLUE_DISCORD](#enable_blue_discord)

### IPBoard
If using IPBoard, the following need to be set
 - [IPBOARD_ENDPOINT](#ipboard_endpoint)
 - [IPBOARD_APIKEY](#ipboard_apikey)
 - [IPBOARD_APIMODULE](#ipboard_apimodule)

### Openfire
If using Openfire, the following need to be set
 - [JABBER_URL](#jabber_url)
 - [JABBER_PORT](#jabber_port)
 - [JABBER_SERVER](#jabber_server)
 - [OPENFIRE_ADDRESS](#openfire_address)
 - [OPENFIRE_SECRET_KEY](#openfire_secret_key)
 - [BROADCAST_USER](#broadcast_user)
 - [BROADCAST_USER_PASSWORD](#broadcast_user_password)
 - [BROADCAST_SERVICE_NAME](#broadcast_service_name)

### Mumble
If using Mumble, the following need to be set
 - [MUMBLE_URL](#mumble_url)
 - [MUMBLE_SERVER_ID](#mumble_server_id)

### Teamspeak3
If using Teamspeak3, the following need to be set
 - [TEAMSPEAK3_SERVER_IP](#teamspeak3_server_ip)
 - [TEAMSPEAK3_SERVER_PORT](#teamspeak3_server_port)
 - [TEAMSPEAK3_SERVERQUERY_USER](#teamspeak3_serverquery_user)
 - [TEAMSPEAK3_SERVERQUERY_PASSWORD](#teamspeak3_serverquery_password)
 - [TEAMSPEAK3_VIRTUAL_SERVER](#teamspeak3_virtual_server)
 - [TEAMSPEAK3_PUBLIC_URL](#teamspeak3_public_url)

### Discord
If connecting to a Discord server, set the following
 - [DISCORD_SERVER_ID](#discord_server_id)
 - [DISCORD_USER_EMAIL](#discord_user_email)
 - [DISCORD_USER_PASSWORD](#discord_user_password)

## Optional
### Standings
To allow access to blues, a corp API key is required to pull standings from. Corp does not need to be owning corp or in owning alliance. Required mask is 16 (Communications/ContactList)
 - [CORP_API_ID](#corp_api_id)
 - [CORP_API_VCODE](#corp_api_vcode)

### Jacknife
To view APIs on a different Jacknife install, set [JACK_KNIFE_URL](#jack_knife_url)

### Auto Groups
Groups can be automatically assigned based on a user's corp or alliance. Set the following to `True` to enable this feature.
 - [MEMBER_CORP_GROUPS](https://github.com/R4stl1n/allianceauth/wiki/Settings#member_corp_groups)
 - [MEMBER_ALLIANCE_GROUPS](https://github.com/R4stl1n/allianceauth/wiki/Settings#member_alliance_groups)
 - [BLUE_CORP_GROUPS](https://github.com/R4stl1n/allianceauth/wiki/Settings#blue_corp_groups)
 - [BLUE_ALLIANCE_GROUPS](https://github.com/R4stl1n/allianceauth/wiki/Settings#blue_alliance_groups)

# Description of Fields
## Django
### BASE_DIR
Used to generate the filesystem location of the AllianceAuth install
### SECRET_KEY
A random string used in cryptographic functions, such as password hashing. This should not be changed once AllianceAuth is installed or user accounts will be inaccessible.
###DEBUG
Replaces the generic `SERVER ERROR (500)` page when an error is encountered with a page containing a traceback and variables. May expose sensitive information so not recommended to be `True` in production.
### TEMPLATE_DEBUG
Similar to `DEBUG`, renders a traceback page if an error is encountered while rendering a template.
### ALLOWED_HOSTS
A list of addresses used to validate headers: AllianceAuth will block connection coming from any other address unless `DEBUG`is `True`
### BROKER_URL
Address of the task broker - for a normal install, this is a RabbitMQ service
### CELERYBEAT_SCHEDULER
Python module responsible for storing future tasks.
### INSTALLED_APPS
A list of all apps the Django core should manage. Roughly corresponds to each subfolder in the AllianceAuth install folder.
### MIDDLEWARE_CLASSES
A list of middlewares.
### ROOT_URLCONF
The first url configuration loaded, from which app-specific url configurations may be loaded.
### WSGI_APPLICATION
Location of the WSGI application for serving web requests.
### DATABASES
List of databases available. Contains the Django database, one for phpbb3, and one for mumble.
### TEMPLATE_CONTEXT_PROCESSORS
List of context processors which pass variables to templates during rendering.
### TEMPLATE_DIRS
List of folders from which templates will be loaded, starting at the top of the list.
### STATICFILES_DIRS
List of folders from which static files will be loaded, starting at the top of the list.
### LANGUAGE_CODE
Friendly name of the local language.
### TIME_ZONE
Friendly name of the local timezone.
### USE_I18N
Localization.
### USE_L10N
Localization.
### USE_TZ
Localization.
### STATIC_URL
Absolute URL to serve static files from.
### STATIC_ROOT
Root folder to store static files in.
### EVEWHO_CACHE_DIR
Directory for storing the sqlite cache database for `requests_cache` in the EveWho manager.
## ALLIANCE / CORP TOGGLE
### IS_CORP
Used to determine the criteria used for member and blue validation, either requiring membership in the corp or alliance specified later, and being a standing of the corp or alliance specified later.
## EMAIL SETTINGS
### DOMAIN
The URL to which emails will link.
### EMAIL_HOST
The host address of the email server.
### EMAIL_PORT
The host port of the email server.
### EMAIL_HOST_USER
The username to authenticate as on the email server.
### EMAIL_HOST_PASSWORD
The password of the user used to authenticate on the email server.
### EMAIL_USE_TLS
Enable TLS connections to the email server.
## Front Page Links
### KILLBOARD_URL
Link to a killboard.
### EXTERNAL_MEDIA_URL
Link to another media site, eg YouTube channel.
### FORUM_URL
Link to forums.
## Default Group Settings
### DEFAULT_AUTH_GROUP
Name of the group members of the owning corp or alliance are put in.
### DEFAULT_BLUE_GROUP
Name of the group blues of the owning corp or alliance are put in.
### MEMBER_CORP_GROUPS
If `True`, add members to groups with their corp name, prefixed with `Corp_`
### MEMBER_ALLIANCE_GROUPS
If `True`, add members to groups with their alliance name, prefixed with `Alliance_`
### BLUE_CORP_GROUPS
If `True`, add blues to groups with their corp name, prefixed with `Corp_`
### BLUE_ALLIANCE_GROUPS
If `True`, add blues to groups with their alliance name, prefixed with `Alliance_`
## Alliance Service Setup
### ENABLE_AUTH_FORUM
Allow members of the owning corp or alliance to generate accounts on a Phpbb3 install.
### ENABLE_AUTH_JABBER
Allow members of the owning corp or alliance to generate accounts on an Openfire install.
### ENABLE_AUTH_MUMBLE
Allow members of the owning corp or alliance to generate accounts on a Mumble install.
### ENABLE_AUTH_IPBOARD
Allow members of the owning corp or alliance to generate accounts on an IPBoard install.
### ENABLE_AUTH_TEAMSPEAK3
Allow members of the owning corp or alliance to generate accounts on a Teamspeak3 install.
### ENABLE_AUTH_DISCORD
Allow members of the owning corp or alliance to generate accounts on a Discord server.
## Blue Service Setup
### ENABLE_BLUE_FORUM
Allow blues of the owning corp or alliance to generate accounts on a Phpbb3 install.
### ENABLE_BLUE_JABBER
Allow blues of the owning corp or alliance to generate accounts on an Openfire install.
### ENABLE_BLUE_MUMBLE
Allow blues of the owning corp or alliance to generate accounts on a Mumble install.
### ENABLE_BLUE_IPBOARD
Allow blues of the owning corp or alliance to generate accounts on an IPBoard install.
### ENABLE_BLUE_TEAMSPEAK3
Allow blues of the owning corp or alliance to generate accounts on a Teamspeak3 install.
### ENABLE_BLUE_DISCORD
Allow blues of the owning corp or alliance to generate accounts on a Discord server.
## Corp Configuration
### CORP_ID
EVE corp ID of the owning corp, if `IS_CORP` is set to `True`
## CORP_NAME
Name of the owning corp, if `IS_CORP` is set to `True`
## CORP_API_ID
The ID of an API key for a corp from which to pull standings, if desired. Needed for blues to gain access.
## CORP_API_VCODE
The verification code of an API key for a corp from which to pull standings, if desired. Needed for blues to gain access.
## Alliance Configuration
### ALLIANCE_ID
EVE alliance ID of the owning alliance, if `IS_CORP` is set to `False`
### ALLIANCE_NAME
Name of the owning alliance, if `IS_CORP` is set to `False`
## API Configuration
### MEMBER_API_MASK
Required access mask for members' API keys to be considered valid.
### MEMBER_API_ACCOUNT
If `True`, require API keys from members to be account-wide, not character-restricted.
### BLUE_API_MASK
Required access mask for blues' API keys to be considered valid.
### BLUE_API_ACCOUNT
If `True`, require API keys from blues to be account-wide, not character-restricted.
## HR Configuration
### JACK_KNIFE_URL
Link to an install of [eve-jackknife](https://code.google.com/archive/p/eve-jackknife/)
## Forum Configuration
### IPBOARD_ENDPOINT
URL to the `index.php` file of a IPBoard install's API server.
### IPBOARD_APIKEY
API key for accessing an IPBoard install's API
### IPBOARD_APIMODULE
Module to access while using the API
## Jabber Configuration
### JABBER_URL
Address to instruct members to connect their jabber clients to, in order to reach an Openfire install
### JABBER_PORT
Port to instruct members to connect their jabber clients to, in order to reach an Openfire install
### JABBER_SERVER
Server name of an Openfire install
### OPENFIRE_ADDRESS
URL of the admin web interface for an Openfire install.
### OPENFIRE_SECRET_KEY
Secret key used to authenticate with an Openfire admin interface.
### BROADCAST_USER
Openfire user account used to send broadcasts from.
### BROADCAST_USER_PASSWORD
Password to use when authenticating as the `BROADCAST_USER`
### BROADCAST_SERVICE_NAME
Name of the broadcast service running on an Openfire install
## Mumble Configuration
### MUMBLE_URL
Address to instruct members to connect their Mumble clients to.
### MUMBLE_SERVER_ID
ID of the Mumble server on which to perform user/group updates in the database.
## Teamspeak3 Configuration
### TEAMSPEAK3_SERVER_IP
IP of a Teamspeak3 server on which to manage users.
### TEAMSPEAK3_SERVER_PORT
Port on which to connect to a Teamspeak3 server at the `TEAMSPEAK3_SERVER_IP`
### TEAMSPEAK3_SERVERQUERY_USER
User account with which to authenticate on a Teamspeak3 server.
### TEAMSPEAK3_SERVERQUERY_PASSWORD
Password to use when authenticating as the `TEAMSPEAK3_SERVERQUERY_USER`
### TEAMSPEAK3_VIRTUAL_SERVER
ID of the server on which to manage users.
### TEAMSPEAK3_PUBLIC_URL
Address to instruct members to connect their Teamspeak3 clients to.
## Discord Configuration
### DISCORD_SERVER_ID
The ID of a Discord server on which to manage users.
### DISCORD_USER_EMAIL
The email address of the user account used to manage a Discord server.
### DISCORD_USER_PASSWORD
The password used to authenticate alongside the `DISCORD_USER_EMAIL`
## Logging Configuration
This section is used to manage how logging messages are processed.