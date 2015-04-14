# Create app and deployments
An application is a collection of deployments. You can think of an application as the parent and the deployments as all the child components required to make the application run (code, confs, etc.) Creating a new application is now done via the web UI:

https://twonicorn.mycompany.com/cp/application?mode=add

## Fields for humans
The first two fields are so that humans can more easily reference what application this is.

### Name
A friendly name of the application.

### Nodegroup
The server class that this application runs on.

## Deploys
The following deploy types are supported. Note that for any type, you can only insert one instance of the SCM revision into the db. If a given revision of an artifact has already been built and inserted into the db, you must create a new commit before you can insert that artifact again.

### conf
Configuration files checked into an svn or git repository. Directories must be created in the repository at the top level, one for each environment (dev, qat, prd). When a commit is made to the repository, the build job detects the change and updates the config revision for the given environment in twonicorn. When the deploy script is run on the server(s) running the application, it detects that there is a new revision and rsyncs (without delete) all the files from the conf dir in the SCM to the Deploy Path in twonicorn (i.e. /app/tomcat/conf/)

TODO: Make the number of envs and their names configurable.

### war
When the deploy script is run on the server(s) running the application, it detects that there is a new revision of the war file and downloads it via http from the repository (nexus), unpacks it in a temporary directory, and rsyncs it (with delete) to the 'current' subfolder underneath the Deploy Path specified in twonicorn. For example, if you specified '/app/tomcat/webapp' as the Deploy Path, your app will be installed in '/app/tomcat/webapp/current/'

TODO: Make the target dir (aka current) configurable.

### jar
When the deploy script is run on the server(s) running the application, it detects that there is a new revision of the jar file and downloads it via http from the repository (nexus) to a temporary directory, renames it to the name defined in Package Name, and rsyncs it (with delete) to the Deploy Path.

NOTE: Package Name is required for this type.

### tar
When the deploy script is run on the server(s) running the application, it detects that there is a new revision of the tar file and downloads it via http from the repository (nexus) to a temporary directory. It then expands the tar file in a temporary directory and rsnycs (with delete) each directory contained in the tar file to the directory specified as the Deploy Path. So if your tarball contains directories named dir1, dir2, dir3, and your Deploy Path is defined as '/app/tarball', you will end up with '/app/tarball/dir1', '/app/tarball/dir2', and '/app/tarball/dir3'.
python

When the deploy script is run on the server(s) running the application, it detects that there is a new revision of the package file and installs it via pip to the subdirectory 'venv' under the Deploy Path specified in twonicorn. It will create the virtualenv in the venv directory if it does not already exist.

NOTE: Package Name is required for this type.

## Update your build jobs
### Calling inject.py
The inject.py script requires a custom written wrapper in order to determine the inputs that it needs. This allows for the inject.py script to take a consistent set of inputs and be used with any build or CI system you wish. An example wrapper script has been included in the `bin` directory that is based on building artifacts/confs with jenkins. You can use this script as written, customize it to fit your environment, or write your own from scratch.

## Update your application init script

### Calling deploy.py
In your application's init script, in the start function prior to actually starting the application, add the following:

    APP_ID=1
    su - $APP_USER -c "/app/twonicorn/bin/deploy.py -i ${APP_ID}"
    # If it fails, throw an error but keep going.
    if [[ $? -ne 0 ]] ; then
      echo -e "\nERROR - The twonicorn process failed.\n"
    fi

The APP_ID should match the application id that you created in twonicorn. If the twonicorn process fails for any reason the application will continue to start with the code/conf it already has.




# Development Workflow
Code and configuration is checked into an SCM system and built via jobs (jenkins. travis ci, team city, etc.). At the end of the build job, we call the inject_wrapper script which in turn calls inject.py with the needed inputs, which then updates the twonicorn database with new artifact assignments. Deploying then just becomes a matter of  restarting the application on the server where it runs. When the application is restarted, it checks in with the twonicorn API to see if there are any new artifact assignments for the application, and if so, downloads and installs them prior to starting back up.

## Dev/Qat releases
Artifacts/confs that are built for the dev and qat environments are automatically made live immediately. This means that they will be installed on dev/qat servers the next time the application is restarted. Production artifacts require being "promoted" before they will be installed.

## Production Releases
When an artifact is built for qa, or conf change is committed to the prd folder, when inject.py is run, it will produce a link to a "promote to prod url" such as this:

07:44:15 INFO    - Promote to prod url: https://twonicorn.mycompany.com/promote?deploy_id=4&artifact_id=218&to_env=prd&commit=false

The promote to prod URL link(s) (one for each conf and artifact) is what you will need in order to perform a production release. Then, all that has to happen is that someone with 'promote to prod' permission in twonicorn will click on the link(s) and approve the promotion to production. The "promotes" the artifact/conf to the active state in production, after which the application is restarted and the new code deployed.