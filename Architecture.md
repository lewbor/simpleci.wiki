# System architecture

SimpleCI consist of some independent components:
- [frontend](https://github.com/simpleci/frontend) - Frontend part
- [dispatcher](https://github.com/simpleci/dispatcher) - Creates a build jobs, logs processing, etc.
- [worker](https://github.com/simpleci/worker) - Run jobs and transfer job logs to dispatcher.