This page contains information on the current plans, steps, issues to the migrating of the [current NEPAnode site](http://nepanode.anl.gov) now running on:
+ Geonode 2.0 
- Geoserver 2.2.1
+ CentOS 6.5 

**TO**
+ Geonode 2.4b7 
- Geoserver 2.5
+ Ubuntu 14.04

____
#Standing up new NEPAnode Site
Deployed an Amazon EC2 instance using:
+ [Ubuntu 14.04 (LTS) 64-bit (HVM) ](https://aws.amazon.com/marketplace/pp/B00JV9TBA6/ref=portal_asin_url)
- [Same used by FISMA Compliant version so to recreate later using Hardening Scripts](https://github.com/DOE-NEPA/ubuntu-lts)
1. Built Geonode from testing ppa
    //
    $ sudo add-apt-repository ppa:geonode/testing
    $ sudo apt-get update
    $ sudo apt-get install geonode
1. updated IP with Amazon assigned Elastic IP
    $ sudo geonode-updateip XXX.X.X.X
1. turned ubuntu user into geonode superuser
    $ geonode createsuperuser
1. Entered ubuntu user and set pass ...

# Installed Geonode_Project template for Isolation and Customization in Virtualenvironment
> Initially tried without virtualenv but system default installed WSGI python web server adapter against Python 3.4 causing errors

1. Setup new Virtualenv = nepanode in home directory '/home/ubuntu' so '/home/ubuntu/nepanode' to root '/nepanode' to ubuntu user 
