This draft document is intended to describe the components of a minimal
viable online testing and continuous integration system.

## Front End

The primary input to ocamlot will be platform integration requests in
the form of GitHub Pull Requests. To detect this signal, an ocamlot
agent with a public address will register for *pull_request*,
*pull_request_review_comment*, and *status* events on a collection of
platform repositories. Initially, the only repository monitored will be
OCamlPro/opam-repository. On start-up and at a regular interval, ocamlot
will synchronize its internal state with the state of its wards.

## Back End

When a pull request is detected, the ocamlot agent will inspect the
requested modifications and determine a suitable test strategy. In most
cases, this strategy will involve the instantiation of several virtual
machines on distributed systems. These tasks will be queued and
participating systems will extract commands, boot baseline VM images,
load the platform revisions under test, and report their results back to
ocamlot.

### Queuing

Upon inspecting a request, ocamlot will determine which work queues to
populate based on:

* Architecture support levels
* Compiler support levels
* Package categorization
* Package dependencies
* Package centrality

Generally, primary architectures and compilers will always be
tested. Platform-standard packages will receive higher priority and
increased scrutiny. Packages with non-OCaml dependencies will require
broader tests. Foundational packages may be tested in an increased
number of version combinations to reduce downstream maintanance burden.

### Booting

Once the test edicts have been advertized, each individual knight that
monitors the work queues may accept the test task, remove (or decrement)
the task from the queue, and spin up a machine instance to execute the
task.

### Testing

After the VM has booted, an opam install request will be run inside the
VM and, subsequently, some number of tests may be evaluated against the
newly built system. Initially, only build tests will be supported.

## Reporting

When a test suite has completed, ocamlot will then aggregate the results
and liaise between platform maintainers and package developers via the
GitHub pull request and the ocaml.org site. This output will be in the
form of compilation and test reports on the ocaml.org site and summaries
of same in the GitHub discussion. Ocamlot may then continue to monitor
the pull request for statistical purposes or to detect further test
requests by participants. In this way, ocamlot will be a bot in much the
same capacity as an IRC bot. The GitHub Status API will be used to
record and track at-a-glance the test status of each pull request.

## Protocols

The task queue protocol is the most fundamental. An online repository of
baseline machine images will also be required. Finally, a build and test
reporting protocol is necessary inform the relevant ocamlot agent of
integration outcome.

## Libraries

re, uri, cohttp, atd, atdgen, github, opam, ocaml-zmq, something for xen?

## Evolution

It would be desirable for contributing machines to require minimal
intervention even in the face of backwards-incompatible ocamlot
updates. To achieve this, a minimal configurator protocol would be
required which can direct the self-update of a knight via "opam
reinstall ocamlot" and a restart of the worker agent. This feature is
not necessary for the initial version but would be essential for the
long-term health of the system.
