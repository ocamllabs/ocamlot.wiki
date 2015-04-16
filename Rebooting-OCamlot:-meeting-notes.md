## 13 Apr 2015

_with Qi, David and Thomas_

### Current State

We currently have 3 systems to test OCaml packages:

#### Travis CI

https://github.com/ocaml/opam-repository/blob/master/.travis-ci.sh

The script is run on every pull request to the ocaml/opam-repository and it tests only the submitted package (only the given version, we one possible set of dependencies: the one returned by opam when installing the package from scratch). When the build is finished, some lights are turned red or green on the pull request and the build results (logs and build products) are thrown away. The scripts are run by Travis in an ubuntu environment, using openvz. The limit for runs is 50 minutes. They also have some (very slow) OSX builder.

#### Bulk logs

https://github.com/avsm/opam-bulk-builder

The scripts create docker images for various OS (debian, ubuntu, centos, etc) and run them on one of our 48 core box. They need to be run manually (Anil runs them every day now).
The log results are pushed to https://github.com/avsm/opam-bulk-logs (which are then pushed to http://opam.ocaml.org/builds/). Every packages for every version is tentatively built. The built artefacts are thrown away.

#### Ocamlot

David Sheets's prototype to tests things. Prototype available at https://github.com/ocamllabs/ocamlot These are not used today.

Contains a lot of things:
1. a set of regexp to analyse build logs and help triaging issues
2. a set of types to characterise a run (architecture, os, ocaml-version, etc...)
3. a Github pull-request listener 
4. a queue to distribute tasks to worker
5. a webserver to coordinate the work, listen to new PR and display results
6. some heuristic to guess which part of the state space to explore to test a new package

### Next Steps

It be related to refresh ocamlot, cut the interesting pieces and redesign / implement the missing ones and deploy it for testing OCaml packages.

#### Triaging

A good first task to see how everything fits together would be to extract the triaging regexp of ocamlot into a separate repository and plug it to the Travis Ci infrastructure, to help people submitting packages to triage the errors. This means:

- have a command-line tool that you can run on a build log file, and which will give interesting triaging hints
- (optional) have some automatic tests to check that there is no regression in the regexp engine in case the compiler / tools output format change
- make the binary available online somewhere
- modify the Travis CI scripts of ocaml/opam-repository to download and call the new tool and comment back on the pull-request (this need to use Travis-senv (you might need to use https://github.com/avsm/travis-senv to inject Github tokens into the environment)

Once that's done, you will be familiar with the Travis CI scripts and the Github workflows and APIs.

#### Persisting

We want to persist build logs (and maybe build artefacts, tests result, benchmarks results, etc...) instead of throwing them away. To do so, we would like to use Irmin, our new Git-like database. More precise spec later.

#### Coordination

We also want to use Irmin to control the distribution of tasks between a controller (which will listen to Github PR) and a cluster of docker builders (which will leave either in the lab or in the cloud). To do this, we are thinking than a system like CIEL (http://anil.recoil.org/papers/2011-nsdi-ciel.pdf) is a good idea. This needs to be written completely from scratch.

David is writing a new tool to watch Github pull requests, which will be able to add inputs to the system. What need to be done roughly: execution engine inspired by CIEL. More complete specs later.
