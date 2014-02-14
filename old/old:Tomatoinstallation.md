# ToMaTo Installation
ToMaTo needs a recent Debian-based system to run on (tested with Debian Squeeze 6.0 and Ubuntu 10.10). For a minimal installation this system can be a virtual machine (even on a ToMaTo host). All the installation steps must be executed as root.

1. Install the ToMaTo repository by adding the following line to `/etc/apt/sources.list`

        deb http://fileserver.german-lab.de/files/debian/ squeeze main

2. Update the repository data with

        $ apt-get update

    There might be a warning about a missing public key. This can be ignored as it will be fixed in the next step.

3. Install the repository key with

        $ apt-get install --allow-unauthenticated -y glab-debian-archive-keyring
        $ apt-get update

4. Install the ToMaTo software with

        $ apt-get install tomato-backend tomato-web

    If the database configuration prompts for a password, just press ENTER. (Password-less database access)

5. Configure the ToMaTo backend by editing the file `/etc/tomato/backend.conf`

    If the default htpasswd backend should be used the admin password must be set with

        $ htpasswd /etc/tomato/users admin

6. Start the ToMaTo backend with

        $ /etc/init.d/tomato-backend start

7. Configure the ToMaTo webfrontend by editing the file `/etc/tomato/webfrontend.conf`

8. Activate the ToMaTo webfrontend in apache with

        $ a2ensite tomato-web
        $ a2dissite default
        $ /etc/init.d/apache2 reload

9. ToMaTo should be running