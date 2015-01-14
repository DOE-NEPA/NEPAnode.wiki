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
    $ sudo apt-get install geonode

Updated IP with Amazon assigned Elastic IP

    $ sudo geonode-updateip XXX.X.X.X
 
Turned ubuntu user into geonode superuser

    $ geonode createsuperuser

Entered ubuntu user and set pass ...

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
