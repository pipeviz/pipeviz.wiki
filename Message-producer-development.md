(copying old stuff out of README)

Pipeviz operates sort of like a log aggregation system: by receiving small bits of input (called “messages”) from a variety of sources. These sources are known collectively as “message producers.”

These are the message producers we currently have:

* `pvc` (pipeviz cli) - a general-purpose, interactive command line tool for reporting information to pipeviz. Typically used by running it from the machine about which you want to report information.
* `pvgit` - a tool for instrumenting and reporting from (local, non-bare) git repositories. Instrumentation makes the repository report automatically as a developer goes about their daily work.

Running `make client-deps` should be sufficient to gather all necessary dependencies. `pvgit`, however, requires libgit2 v0.22; see the instructions from [git2go](https://github.com/libgit2/git2go#installing).

Each of the (Go-based) message producers is located in a subdirectory under `clients/cmd`. To build them, simply `cd` into the respective directory and run `go install`.
