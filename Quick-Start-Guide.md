Once you’ve installed AllianceAuth, perform these steps to get yourself up and running.

First you need a user account. The Django superuser account created during setup is incompatible with most functions of AllianceAuth so please don’t use it as a personal account. Go ahead and register a separate, personal account. Add an API key, and select your main character.

To grant your account access to all the buttons, navigate to the admin interface (http://yourdomain.com/admin) and log in as the superuser. Select `Users`, find the account you just made and select it. Now tick the box for `staff` and grant it every permission except `auth | user | blue_member`

Now your personal account has the same power as the superuser. Go ahead and re-authenticate as yourself in the admin interface by logging out and logging back in.

The big goal of AllianceAuth is the automation of group membership, so we’ll need some groups. In the admin interface, select `Groups`, then at the top-right select `Add Group`. Give it a name and select permissions. A description of permissions can be found in the [readme file](https://github.com/R4stl1n/allianceauth/blob/master/README.md). Repeat for all the groups you see fit, whenever you need a new one.

I’d recommend customizing the fleet fits page. Copy the template and edit:

    mkdir stock/templates

    mkdir stock/templates/registered

    cp stock/templates/registered/fleetfits.html customization/templates/registered/fleetfits.html

    nano customization/templates/registered/fleetfits.html

Personally I usually just add a link to the fits section of our forums, but you can add ship DNA links here if you so desire.

Finally change the link in the password reset email to your domain:

    nano stock/templates/registration/password_reset_email.html

And now you’re good to go.

To start the background processes to sync groups and check api keys, issue these commands:

    screen -dm bash -c 'python manage.py celeryd --verbosity=2 --maxtasksperchild=250 --loglevel=DEBUG'
    screen -dm bash -c 'python manage.py celerybeat --verbosity=2 --loglevel=DEBUG'