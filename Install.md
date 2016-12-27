# Installation

The recommend way to install SimpleCI is to using docker and docker-compose. You can find examples of docker-compose config file in [examples](https://github.com/simpleci/simpleci/tree/master/examples) directory .
Before run, you need to edit some parameters in parameters.env file:
* SECRET - key using to secure data exchange before system components. Example: SECRET=some_secrev_value
* APP_HOST - name of host with running simpleci instance. Example: APP_HOST=http://your.host Host name is need to generate correct external url (push hook, etc).

If you run SimpleCI for a first time, a default user **admin:admin** will created. You can login and then edit user settings in Settings page.

# Settings

After first run you also need to set up some global settings on Settings page.
* Repository settings. You can add gitlab or github repository. To provide access to repository you need to generate a token in profile page.
* Ssh key. To clone repository you need to add ssh deploy key
* Project. Add project and start you first build

# GCE

[GCE](https://cloud.google.com/compute/) can be used for running tests. TODO description