# Requirements

* apache-httpd-2.2.x
* mod_ssl
* mod_wsgi
* Python 2.7
* virtualenv
* pip
* facter

# Installation instructions

## Web UI

Theoretically any modern websever with ssl and wsgi support will work, but for the purposes of this documentation we will be describing an apache-httpd-2.2.x install. Also for the purposes of this documentation, we will install the app to the root directory /opt, but you can change it accordingly to fit your environment.

yum install httpd mod_ssl mod_wsgi
mkdir -p /opt/twonicorn_web/{venv|conf|secret}

## Artifact Injection

## Artifact Deployment