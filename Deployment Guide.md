## Install OwnCloud
Add the OwnCloud community repository
```
$ sudo su
$ cd /etc/yum.repos.d/
$ wget http://download.opensuse.org/repositories/isv:ownCloud:community/CentOS_CentOS-6/isv:ownCloud:community.repo
$ yum -y install owncloud
```

This will install the latest version of Owncloud. If you wish to install an older version, change the command to include the version, e.g:

```
$ yum -y install owncloud-6.0.4-10.1.noarch
```

If you encounter issues where yum still attempts to install the latest version, you can still install older versions manually. e.g:

```
$ wget http://download.opensuse.org/repositories/isv:/ownCloud:/community/RedHat_RHEL-6/noarch/owncloud-6.0.4-10.1.noarch.rpm
$ wget http://download.opensuse.org/repositories/isv:/ownCloud:/community/RedHat_RHEL-6/noarch/owncloud-3rdparty-6.0.4-10.1.noarch.rpm
$ rpm -Uvh owncloud-6.0.4-10.1.noarch.rpm owncloud-3rdparty-6.0.4-10.1.noarch.rpm
```

## Install Cr8it Dependencies
Cr8it has an ePub download feature which is dependent on [Calibre](http://calibre-ebook.com/). To install Calibre:
```
$ sudo -v && wget --no-check-certificate -nv -O- https://raw.githubusercontent.com/kovidgoyal/calibre/master/setup/linux-installer.py | sudo python -c "import sys; main=lambda:sys.stderr.write('Download failed\n'); exec(sys.stdin.read()); main()"
```

The install is supposedly self-contained, but you may get the following error:
```
RuntimeError: Failed to load ImageMagick: libltdl.so.7: cannot open shared object file: No such file or directory
```

In which case you will need to install libtool-ltdl:
```
$ sudo yum -y install libtool-ltdl
```

## Install Cr8it
Switch back to the devel user, install git and clone the repository. If this is a brand new server you will need to create a ssh key ($ ssh-keygen -t rsa), and add it ($ cat ~/.ssh/id_rsa.pub) to the deploy keys on the settings page of the project's github repo.
```
$ sudo yum -y install git
$ git clone git@github.com:IntersectAustralia/owncloud.git
$ cd ownlcloud
$ git submodule init
$ git submodule update
```
 
Now go to owncloud apps subdirectory and link the appropriate folders, but first you will have to change the devel folder permissions so that the apache user can resolve the symlinks
```
$ sudo su
$ cd /home
$ chmod a+x devel/
```
 
If you create the links with the apache user you will also be able to test they are working.
```
$ chsh -s /bin/bash apache # sets a login shell for the apache user
$ su apache
$ cd /var/www/html/owncloud/apps/
$ ln -s /home/devel/owncloud/apps/crate_it
$ ln -s /home/devel/owncloud/apps/file_previewer
```

## Configure Apache
Now test that you can follow the links as the apache user by trying to cd into the linked folders.
Log in as root (sudo su) then edit the OwnCloud Apache config file in /etc/httpd/conf.d/owncloud.conf and add the Options FollowSymLinks line so it looks like the following:

owncloud.conf
```
<Directory /var/www/html/owncloud>
Options FollowSymLinks
AllowOverride All
</Directory>
```
 
Start up Apache and make sure it starts on boot
```
$ sudo su
$ service httpd start
$ chkconfig httpd on
```
### Set Up Admin Account
Set up an admin account on OwnCloud by visiting:
```
http://<HOSTNAME>.intersect.org.au/owncloud/
```
Enter a username and password. Now you should be able to log into Owncloud with the credentials you entered.
 
## Configure Owncloud and Cr8it

### Enable App Framework Plugin
The App Framework plugin is required for cr8it to work properly. To enable the framework, click on the '+ Apps' icon, locate 'App Framework' (NOT 'App Framework for Owncloud'!), then click 'Enable'.

### Enable Cr8it Plugin
The cr8it plugin might not be enabled by default. To do so, click on the '+ Apps' icon, locate 'Cr8it', then click 'Enable'.

### Edit Cr8it Config File

Edit the file '/var/www/html/owncloud/data/cr8it_config.json' with the correct settings. To make sure you have the correct format, simply copy the [sample cr8it config file](https://github.com/IntersectAustralia/owncloud/blob/master/apps/crate_it/sample_cr8it_config.json) into '/var/www/html/owncloud/data/cr8it_config.json', then replace the place-fillers (text in "<>") accordingly.
In particular, please update these entries:
* "mint" - Change the url to your mint server url.  This is where Cr8it get the Creators and Grants lookup information. 
* "publish endpoints" - Change the test sword server (if any) and real sword server (where you'd like to publish to) settings, make sure you have the correct credentials.

The rest of the settings should remain untouched.

Once you have completed the cr8it_config.json file, restart the server:
```
$ sudo su
$ service httpd restart
```
NOTE

If you go to the Crate It page and you cannot see any folders/files, or the metadata section on the right hand side, that the cr8it config file is not set up properly. Edit the file again, then restart the server.

### Smoke Tests
You should now have completed the Cr8it Installation Process. Please run the following smoke tests to ensure the new deployment was successful. 
[Smoke Tests](https://github.com/IntersectAustralia/owncloud/blob/master/apps/crate_it/doc/smoke%20tests.pdf?raw=true)

## Updating Cr8it
Cr8it is an ordinary git repository, so you can just ssh into the server as the devel user, and do a git pull. If you want to switch to a specific tag, you can git checkout <tag>.

## Performance Tweaks
Owncloud and Cr8it can begin to run progressively more slowly. This page documents a few workarounds that may improve performance.

### Disable Apps
In the apps configuration page ('+ Apps' button on the bottom left), disable all apps other than Cr8it.

### Cron Settings
Go into admin settings and change the 'Cron' section to Cron. The default setting is AJAX which means all background tasks are run on every page load!

### Manually Clear Cruft
1. Log in to the server where Owncloud is running
2. Change to root user ('sudo root')
3. Go to the owncloud data directory (.e.g /var/www/html/owncloud/data)

Each user has their own subdirectory here. Within each user's subdirectory there are two other subdirectories that contain artifacts from two owncloud apps in particular that appear to slow down the system ('versions' and 'full text search'). The easiest way to clear these out is to delete the contents of the files_trashbin/ and lucene_index/ directories. 

