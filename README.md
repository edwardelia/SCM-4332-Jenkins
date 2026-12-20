# SCM-4332 Jenkins Companion

This repository contains a Jenkins orchestration pipeline for the Events Booking assignment.

## Project links

- [Main SCM-4332 repository](https://github.com/edwardelia/SCM-4332)
- [Main Jenkinsfile](https://github.com/edwardelia/SCM-4332/blob/master/Jenkinsfile)
- [Local Jenkins job](http://localhost:88/job/SCM-4332/)

The main repository remains the source of truth for Service A, Service B, the protobuf and SOAP contracts, tests, Dockerfiles, Kubernetes manifests, automation scripts, and evidence.

## Companion pipeline

The Jenkinsfile starts the existing Jenkins job named `SCM-4332`, waits for its result, and propagates failure to the companion build. The `DEPLOY_LOCAL` parameter is passed through to the main job and defaults to false.

This companion requires the existing job to be available on the same Jenkins controller. The local job URL is only reachable from the computer hosting Jenkins. The companion has not been run in Jenkins as part of its creation.

## Submission

Submit the GitHub profile URL specified by the assignment. Keep the main assignment repository and this companion accessible only as permitted by the course requirements.

## Recorded build evidence

[jenkins-success.log](Evidence/jenkins-success.log) is the earlier successful Jenkins run copied from the main repository. Its deployment stages were skipped. It is not a run of this companion pipeline.
