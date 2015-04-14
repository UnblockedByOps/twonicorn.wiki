![](https://github.com/CityGrid/twonicorn/blob/master/twonicornweb/static/logo_small.gif)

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

### RDS Triggers

If you are using an RDS instance, you will need to enable the use of triggers. To do so, follow these steps:

    Open the RDS web console.
    Open the “Parameter Groups” tab.
    Find your Parameter Group.
    Select it and issue “Edit Parameters”.
    Look for the parameter ‘log_bin_trust_function_creators’ and set its value to ’1′.
    Save the changes.

### Import schema

Import the schema from `db/twonicorn-schema.sql`

### Import data

TODO: Need explanation/instructions on what the urls/envs mean and how to customize them.

Import the data from `db/twonicorn-data.sql`

## Web UI

### Getting started

Theoretically any modern websever with ssl and wsgi support will work, but for the purposes of this documentation we will be describing an apache-httpd-2.4.x install. These instructions were tested against the amazon marketplace CentOS 7 AMI connected to an RDS instance. Also for the purposes of this documentation, we will install the app to the root directory /app, but you can change it accordingly to fit your environment.

### Install Software

    yum install -y httpd mod_ssl mod_wsgi python-virtualenv gcc openldap-devel git
    mkdir -p /app/twonicorn_web/{conf,secrets}
    cd /app/twonicorn_web/
    virtualenv venv
    cd venv
    . bin/activate
    pip install --allow-external mysql-connector-python mysql-connector-python==1.2.3
    pip install --pre twonicornweb

NOTE: if you have an internal pypi server you may need to add this on the end of the install command for mysql-connector-python:

    --extra-index-url=https://pypi.python.org/simple/

### Install configs

    cd /tmp
    git clone https://github.com/CityGrid/twonicorn.git
    cd twonicorn/conf
    cp twonicorn-secrets.ini /app/twonicorn_web/secrets/twonicorn.ini
    chmod 750 /app/twonicorn_web/secrets/
    chown -R apache: /app/twonicorn_web/secrets/

    cp twonicorn-web.ini /app/twonicorn_web/conf/

    cp twonicorn.wsgi /app/twonicorn_web/conf/

    cp twonicorn-httpd-2.4.conf /etc/httpd/conf.d/twonicorn-httpd.conf


## Artifact Injection

### Install software

    yum install -y git
    rpm -iUvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
    yum install -y python-pip
    pip install gitpython
    rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
    yum install facter

### Install inject script and config

    mkdir -p /app/twonicorn/{bin,conf/facter,logs,secrets}

    cd /tmp
    git clone https://github.com/CityGrid/twonicorn.git
    cd twonicorn
    cp bin/inject.py /app/twonicorn/bin/
    cp conf/twonicorn-client.conf /app/twonicorn/conf/twonicorn.conf

Note:  Protect this file with appropriate permissions as needed. Must be readable by the user that runs the inject script.

    cp conf/twonicorn-secrets.conf /app/twonicorn/secrets/twonicorn.conf
    cp conf/ct_hostname.rb /app/twonicorn/conf/facter/ct_hostname.rb

You will need to customize this file to suit your environment. Please see the section on understanding ct_hostname.rb to for more information on the purpose of this file.

## Artifact Deployment

### Install Software

    yum install git curl

    rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
    yum install facter

    rpm -iUvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
    yum install -y python-pip
    pip install gitpython

### Install deploy script and config

    mkdir -p /app/twonicorn/{bin,conf/facter,logs,manifests,tmp/artifact,secrets}

NOTE: the tmp, manifests, and logs dirs will need to be writeable by whatever user is running deploy.py

    cd /tmp
    git clone https://github.com/CityGrid/twonicorn.git
    cd twonicorn
    cp bin/deploy.py /app/twonicorn/bin/
    cp conf/twonicorn-client.conf /app/twonicorn/conf/twonicorn.conf

Note:  Protect this file with appropriate permissions as needed. Must be readable by the user that runs the deploy script.

    cp conf/twonicorn-client-secrets.conf /app/twonicorn/secrets
    cp conf/ct_hostname.rb /app/twonicorn/conf/facter/ct_hostname.rb

You will need to customize this file to suit your environment. Please see the section on understanding ct_hostname.rb to for more information on the purpose of this file.

# Understanding ct_hostname.rb
Twonicorn requires two custom facts in order to function. These are provided via ct_hostname.rb, and are as follows.

## ct_env
 The ct_env fact determines what environment a server is for (dev, qat, or prd), which in turn determines what code gets deployed to a given box. Code that is assigned to the dev environment in Twonicorn gets deployed to servers with the dev ct_env fact, qat to qat, and prd to prd.
## ct_loc
  The ct_loc fact determines the location of the server. This is used in conjunction with the repo_urls table in the database to determine where a given client (server) will download it's artifacts from. 

For example, say that your build jobs deploy your war files to a nexus repository. You have servers in a datacenter in Dallas, TX and EC2 instances in Amazon. You don't want open a firewall to allow EC2 hosts to connect inbound to your datcenter, so you decide to mirror your nexus repository to an EC2 instance. When a client in the Dallas datacenter contacts the Twonicorn API, it passes the fact 'ct_loc => dfw', Twonicorn looks up the correct repo url for nexus in dfw, and provides the client with the download link to the nexus repository that lives in your datacenter. Conversely, if the client was in EC2, it would pass the fact 'ct_loc => ec2', and Twonicorn would return the download link mapped to your nexus repository in EC2. This allows you to specify multiple urls for the same repository that make sense based on geography/security and the configuration of your infrastructure.

NOTE: We currently determine these facts by parsing our hostnames, but you are of course free to use any method you like.