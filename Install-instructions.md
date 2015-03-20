[[_TOC_]]

# Requirements

* apache-httpd-2.x
* mod_ssl
* mod_wsgi
* mysql db
* Python 2.7
* virtualenv
* pip
* facter

# Installation instructions

## Web UI

### Disclaimer

Theoretically any modern websever with ssl and wsgi support will work, but for the purposes of this documentation we will be describing an apache-httpd-2.4.x install. These instructions were tested against the amazon marketplace CentOS 7 AMI connected to an RDS instance. Also for the purposes of this documentation, we will install the app to the root directory /app, but you can change it accordingly to fit your environment.

NOTE: if you have an internal pypi server you may need to add this on the end of the install command for mysql-connector-python:

`--extra-index-url=https://pypi.python.org/simple/` 

## Artifact Injection

## Artifact Deployment