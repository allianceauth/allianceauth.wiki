As AllianceAuth is developed, new features are added while old bugs are repaired. It’s good practice to keep your instance of AllianceAuth up to date.

In general, the update process has 4 steps:
 - download the latest code
 - generate new models in the database
 - update current models in the database
 - rebuild web cache

To perform each of these steps, you’ll need to be working from the console in the AllianceAuth directory. Usually `cd ~/allianceauth`

Now we execute the commands in this order:

    git pull

    sudo pip install -r requirements.txt

    python manage.py syncdb

    python manage.py evolve --hint --execute

    python manage.py collectstatic

If there are errors, consult the specific post regarding the upgrade.