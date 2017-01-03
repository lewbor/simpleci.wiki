## Project configuration
To configure project you need to add .simpleci.yml config file in root of your repository. 

## Pipeline
SimpleCI build is a pipeline - set ob jobs. Jobs are groupping in stages, where each stage consist of one or more jobs. All build task in stage are executed in parallel. Next stage will run only if previous stage finished success. For example, you can define a 2 stages - test and deploy. If all jobs in test stage finished success then deploy stage will start.

## Examples
Examples of configuration files:
* [Sylius - php](https://github.com/lewbor/simpleci.examples.Sylius/blob/simpleci_testing/.simpleci.yml),
* [Magento2 - php](https://github.com/lewbor/simpleci.examples.magento2/blob/simpleci_testing/.simpleci.yml)
* [OpenBLAS - c](https://github.com/lewbor/simpleci.examples.OpenBLAS/blob/simpleci_testing/.simpleci.yml)
* [Kanboard - php](https://github.com/lewbor/simpleci.examples.kanboard/blob/simpleci_test/.simpleci.yml)
* [Sympy - python](https://github.com/lewbor/simpleci.examples.sympy/blob/simpleci_testing/.simpleci.yml)

## .simpleci.yml file structure
.simpleci.yml have a two main sections:
* stages - describe a build pipeline
* Description of each stage in pipeline

Stage description consist of following sections:
* matrix - list of config of docker images. There are one build image and multiple links
* env - global environment vars for all jobs in stage
* cache - project cache description. [More info](https://github.com/simpleci/simpleci/wiki/Cache)
* before_script
* script
* after_success
* after_failure
* after_script

## Env variables 
Available env vars:
* CI=true
* CONTINUOUS_INTEGRATION=true
* DEBIAN_FRONTEND=noninteractive
* BUILD_DIR=/home/simpleci/build - project build dir
* JOB_STAGE - current job stage (see info about build structure)
* BUILD_ID
* BUILD_NUMBER
* JOB_ID
* JOB_NUMBER
* COMMIT - commit hash of current build
* COMMIT_RANGE Example: COMMIT_RANGE =7891394fe7736692cbc7f630573043964c24bfff...a05508134dcb94e470e25038c3d68a3609b5e347
* BRANCH - current branch (if available). Example: BRANCH =simpleci_testing
* TAG - current tag (if available). Example:  TAG=0.6.1

## Build images
For running builds you need to specify a docker image. There are a common build images but you can buildyou own image for your project. [More info about images](https://github.com/simpleci/simpleci/wiki/Testing-Images)

## External runners
SimpleCI can use external providers (like Google compute) to run you builds. [More info about providers](https://github.com/simpleci/simpleci/wiki/Providers)

