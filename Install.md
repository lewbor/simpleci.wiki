# Installation

The recommend way to install SimpleCI is to using docker and docker-compose. You can find examples of docker-compose config file in [examples](https://github.com/simpleci/simpleci/tree/master/examples) directory .
Before run, you need to edit some parameters in parameters.env file:
* SECRET - key using to secure data exchange before system components. Example: HOST=691bc3ec-f011-11e5-9ce9-5e5517507c66

If you run SimpleCI for a first time, a default user admin:admin will created. You can edit user settings in Profile page.

# Settings

After first run you also need to set up some global settings on Settings page.

# GCE

[GCE](https://cloud.google.com/compute/) can be used for running tests. TODO description