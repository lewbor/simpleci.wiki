## Providers

Currently SimpleCI supports only Google compute provider. 

## Google compute

To add a google compute provider for you projects you need go to Settings page -> Providers -> Google compute providers and add a provider. Then edit your project and specify added provider as provider for project.

### Provider options

When creating google compute provider you need to specify a snapshot. Shapshot is a image with your docker images and other stuff need to run builds. Snapshot **must contain** a docker engine and [worker](https://hub.docker.com/r/simpleci/worker/) image. 
Example of snapshot builder - [shapshot-creator](https://github.com/lewbor/gcloud-snapshot-creator). This builder create a instance on google cloud, installed docker engine, worker and other project images, create a snapshot and removed a instance.