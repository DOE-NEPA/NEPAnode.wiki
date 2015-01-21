This page contains information on the current plans, steps, issues to the migrating of the [current NEPAnode site](http://nepanode.anl.gov) now running on:
+ Geonode 2.0 
- Geoserver 2.2.1
+ CentOS 6.5 

**TO**
+ Geonode 2.4b7 
- Geoserver 2.5
+ Ubuntu 14.04

____
##Standing up new NEPAnode Site
Deployed an Amazon EC2 instance using:
+ [Ubuntu 14.04 (LTS) 64-bit (HVM) ](https://aws.amazon.com/marketplace/pp/B00JV9TBA6/ref=portal_asin_url)
- [Same used by FISMA Compliant version so to recreate later using Hardening Scripts](https://github.com/DOE-NEPA/ubuntu-lts)

Built Geonode from testing ppa

    $ sudo add-apt-repository ppa:geonode/testing
    $ sudo apt-get update
    $ sudo apt-get -y install geonode

Turned ubuntu user into geonode superuser

    $ geonode createsuperuser

Updated IP with Amazon assigned Elastic IP

    $ sudo geonode-updateip XXX.X.X.X
 
Entered "Ubuntu" as user and set pass ...

## Installed Geonode_Project template for Isolation and Customization in Virtualenvironment
> Initially tried without virtualenv but system default installed WSGI python web server adapter against Python 3.4 causing errors

Setup new Virtualenv called nepanode in home directory:
'/home/ubuntu' 

So '/home/ubuntu/nepanode' to root user and '/nepanode' to ubuntu user

All python work should be done with virtualenv activated, to activate

    $ source /nepanode/bin/activate

Then cd into virtualenv home

    $ cd nepanode

### Installing geonode_project template

[Used 2.4 Branch from Simone's repository as the template geonode_project](https://github.com/simod/geonode-project/tree/2.4)

    $ django-admin startproject my_geonode --template=https://github.com/simod/geonode-project/archive/2.4.zip -epy,rst
    $ sudo pip install -e nepanode

Followed additional instructions in [geonode_project README](https://github.com/simod/geonode-project/tree/2.4#usage) to modify apache WSGI path... 

> geonode_project asks as a template mask over a Geonode project, allowing us to:
> + install custom 3rd party apps
> + override settings.py with local_settings.py
> + override css and html templates
> - base.html with site_base.html to override css script ref
> - index.html with site_index.html to override django's template blocks to modify sites content

##Adding Zinnia - 3rd Party Django Blogging App

> Attempted to install using pip and pypi repository. Failed installation due to Django version requiring 1.7 instead of Geonode version used Django 1.6

Reading Changelog for Zinnia located latest version of 0.14 which supported v1.6. Instead used specfic tagged version v0.14.3; rather than do this from a direct pip install via github.

    pip install -e git://github.com/{ username }/{ reponame }.git@{ tag name }#egg={ desired egg name }

I instead forked zinnia on github and installed locally using git checkout so to manage pull requests in the future.

    git clone https://github.com/DOE-NEPA/django-blog-zinnia
    git tag -l
    git checkout tags/v0.14.3
    cd django-blog-zinnia
    sudo python setup.py install

Edited settings.py and urls.py per Zinnia documentation on installation

    cd /nepanode/nepanode
    python manage.py syncdb
    python manage.py collectstatic
    sudo service apache2 restart

Synced and installed without error running at url /blog/ still need to customize navigation tab and css

> Geonode and all python applications will install into virtualenv directory at `> usr/lib/python2.7/site-packages`

## Migrating NEPAnode Old Geoserver Data Directory to New Site

First I created a snapshot of NEPAnode volume with Geoserver's Data Directory ~140GB, created a Volume from the snapshot in the same AWS Region as the new running NEPAnode site. Attached the volume to running instance. 

Mounted the new volume

    $ sudo su
    $ mount /dev/xvdf /media/oldnepanode
    $ cd /media/oldnepanode

Investigated the old running nepanode to locate geoserver's data directory and translating this to new mounted volume cd to parent directory at

    $ cd /media/oldnepanode/src/noaa_geonode/geoserver/geoserver/data/

Used Geoserver's Store import web interface to more easily browse directories to compare folders and files between data directories - see screenshot for path (Geoserver Admin -> Stores -> New Store -> Shapefile -> Browse)...

Discovered that new site structures Geoserver's workspaces differently

Old (lefthand in pic below) =  workspaces/ geonode/
New (righthand in pic below)=  workspaces/ geonode/ datastore/

![Old Geoserver (Left) New (Right)](https://cdn.mediacru.sh/-/-066FM-SgslX.jpeg)

Since only one test layer existed deleted the test layers from new nepanode site prior to copying the contents from the old contents 

**For Raster Data - [List of Raster Data Migrated](https://gist.github.com/DOE-NEPA/309e55eb1362da35bead)**

`$ cp -a /media/oldnepanode/src/noaa_geonode/geoserver/geoserver/data/data/default/. /usr/share/geoserver/data/data/geonode/`

**For Vector Data - [List of Vector Data Migrated](https://gist.github.com/DOE-NEPA/d4cc53dc021d81ed3752)**

`$ cp -a /media/oldnepanode/src/noaa_geonode/geoserver/geoserver/data/workspaces/geonode/geonode2_upload/. /usr/share/geoserver/data/workspaces/geonode/datastore/`

**For Style Sheets and Metadata (SLD & XML) - [List of SLD and XML Files Migrated](https://gist.github.com/DOE-NEPA/7b2f472ad73b699fe114)**

`$ cp -a /media/oldnepanode/src/noaa_geonode/geoserver/geoserver/data/styles/. /usr/share/geoserver/styles/`

**Next Step... Migrate the PostGIS 9.2 tables to PostGIS 9.3**

Old = /media/oldnepanode/pgsql/var/lib/pgsql/data
New = /var/lib/postgresql/9.3/main