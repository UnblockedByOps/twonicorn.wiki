# Requirements

* apache-httpd-2.2.x
* mod_ssl
* mod_wsgi
* mysql db
* Python 2.7
* virtualenv
* pip
* facter

# Installation instructions

## Web UI

Theoretically any modern websever with ssl and wsgi support will work, but for the purposes of this documentation we will be describing an apache-httpd-2.2.x install. Also for the purposes of this documentation, we will install the app to the root directory /opt, but you can change it accordingly to fit your environment.

>    yum install httpd mod_ssl mod_wsgi python-virtualenv gcc openldap-devel
>     mkdir -p /opt/twonicorn_web/{conf,secret}
>     cd /opt/twonicorn_web/
>     virtualenv venv
>     cd venv
>     . bin/activate
>     pip install --allow-external mysql-connector-python mysql-connector-python==1.2.3 
>     pip install -q twonicornweb
>     cd /tmp

NOTE: if you have an internal pypi server you may need to add this on the end of the install command for mysql-connector-python:

`--extra-index-url=https://pypi.python.org/simple/` 

## Artifact Injection

## Artifact Deployment