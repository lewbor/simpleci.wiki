# Project configuration
To configure project you need to add .simpleci.yml config file in root of your repository. 

.simpleci.yml consist of a few sections:
* stages - describe a build pipeline. Pipeline is a set of stages, each stage is a set of build task (jobs). All build task in stage are executed in parallel. Next stage will run only if previous stage finished success. For example, you can define a 2 stages - test and deploy. If all jobs in test stage finished success then deploy stage will start
* Description of each stage in pipeline

Stage description consist of following sections:
* matrix - config of docker images. There are one build image and multiple links
* env
* cache
* before_script
* script
* after_success
* after_failure
* after_script

# Examples
Examples of configuration files:
[Sylius](https://github.com/lewbor/Sylius/blob/simpleci_testing/.simpleci.yml),
[Magento2](https://github.com/lewbor/magento2/blob/simpleci_testing/.simpleci.yml)

# 