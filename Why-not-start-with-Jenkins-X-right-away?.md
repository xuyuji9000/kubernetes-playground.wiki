# Introduction

Yesterday I was playing/fighting with JenkinsX set up on a playground k8s cluster (China environment) according to this [link](https://jenkins-x.io/getting-started/install-on-cluster/).

Take this command `jx compliance run` for example, which is used to check the Jenkins X compliance of the   the playground cluster.

But it got stuck on the first step like `pull gcr.io/heptio-images/sonobuoy:0.13.0` failed. 

And `jx` command is abstracting on top of `sonobuoy` tool, I can't even configuring this underlying tool by passing in parameters.

So I come to realize, Jenkin-X is too high level to start with, although it claims taking care of environments, stages and promotions, etc.

It just abstracts too many tools, [reference](https://www.cloudbees.com/blog/under-hood-jenkins-x-cicd-solution-cloud-applications-kubernetes): 

- Helm: this is actually fragile within China environment, considering quite some charts dependent on urls like `gcr.io`


Which can be fragile in certain environment like China.


# Action

Intead of go with JenkinsX directly, picking the tools abstracted by it, like Jenkins, Skaffold, etc, to start light.

