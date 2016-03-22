# Testing images

* [lewbor/docker-images-php](https://github.com/lewbor/docker-images-php) - Image for php projects testing. It has a  php 5.4, 5.5, 5,6, 7.0. Php versions are managed using phpbew.

# Creating a own image

You can use a own docker image to test your project. The image must meet the following requirements:
* Contain user simpleci with password simpleci
* ssh-daemon
* Allow to run sudo for user simpleci without password confirmation
* Installed programms: git, md5diff