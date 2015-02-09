## Updating Source Code

### Updating Maploom

Steps for Django

    cd /var/lib/geonode/rogue_geonode
    git clone https://github.com/ROGUE-JCTD/django-maploom.git /tmp/django-maploom
    source /var/lib/geonode/bin/activate
    pip install -e /tmp/django-maploom
    python manage.py collectstatic --noinput

Steps for Geoserver

* Add required .jar files to Geoserver's Data Directory
