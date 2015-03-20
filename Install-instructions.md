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

## Database

## Web UI

### Getting started

Theoretically any modern websever with ssl and wsgi support will work, but for the purposes of this documentation we will be describing an apache-httpd-2.4.x install. These instructions were tested against the amazon marketplace CentOS 7 AMI connected to an RDS instance. Also for the purposes of this documentation, we will install the app to the root directory /app, but you can change it accordingly to fit your environment.

### Install Software

>     yum install -y httpd mod_ssl mod_wsgi python-virtualenv gcc openldap-devel git
    mkdir -p /app/twonicorn_web/{conf,secrets}
    cd /app/twonicorn_web/
    virtualenv venv
    cd venv
    . bin/activate
    pip install --allow-external mysql-connector-python mysql-connector-python==1.2.3
    pip install --pre twonicornweb

NOTE: if you have an internal pypi server you may need to add this on the end of the install command for mysql-connector-python:

`--extra-index-url=https://pypi.python.org/simple/` 

### Install configs

    cd /tmp
    git clone https://github.com/CityGrid/twonicorn.git
    cd twonicorn/conf
    cp twonicorn-secrets.ini /app/twonicorn_web/secrets/twonicorn.ini
    chmod 750 /app/twonicorn_web/secrets/
    chown -R apache: /app/twonicorn_web/secrets/
    vim /app/twonicorn_web/secrets/twonicorn.ini
    cp twonicorn-web.ini /app/twonicorn_web/conf/
    vim /app/twonicorn_web/conf/twonicorn-web.ini
    cp twonicorn.wsgi /app/twonicorn_web/conf/
    vim /app/twonicorn_web/conf/twonicorn.wsgi
    cp twonicorn-httpd-2.4.conf /etc/httpd/conf.d/twonicorn-httpd.conf
    vim /etc/httpd/conf.d/twonicorn-httpd.conf



>    cp twonicorn-web.ini /app/twonicorn_web/conf/

>    cp twonicorn.wsgi /app/twonicorn_web/conf/

>    cp twonicorn-httpd-2.4.conf /etc/httpd/conf.d/twonicorn-httpd.conf



## Artifact Injection

## Artifact Deployment