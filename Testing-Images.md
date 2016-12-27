# Creating a own image

You can use a own docker image to test your project. The image must meet the following requirements:
* ssh-daemon (worker login to the build container throw ssh)
* Contain user simpleci with password simpleci
* Allow to run sudo for user simpleci without password confirmation
* Installed programms: git (for git repository), hashdeep (if you use cache)

# Examples

* [lewbor/docker-images-php](https://github.com/lewbor/docker-images-php) - Image for php projects testing. It has a  installed php 5,6, 7.0, nodejs, yarn, java, chromium. PHP versions are managed using phpbew.