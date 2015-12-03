A functioning pipeviz setup has can be divided into three major areas (Four, actually, though it looks like three right now):

* Message Producers
* Daemon (and Semantics)
* Visualizations

These areas correspond directly with the flow of data through the system. As such, the best way to understand the basic way a pipeviz system works is to look at a flow diagram:

![High-level diagram of pipeviz flow](pipeviz-flow.png)

Let’s break down each area a little more.

## Message Producers

Message producers encode information about the state of their world into JSON messages, and send them over HTTP to a pipeviz daemon. In general, the idea is to instrument the software, tools, and other systems in your infrastructure to send these messages automatically as soon as they either achieve or observe some aspect of system state. Each message to pipeviz basically is a statement like “The following states exist” (or “The following states no longer exist”).

For example, a git[hub] message producer might send a message that essentially says, “the following list of commits exist, and are contained in repository X”. A message like this might be sent from a [git hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) script on a developer’s local system whenever they make a commit, or fashioned out of the JSON data Github sends from its [push notification hook](https://developer.github.com/v3/activity/events/types/#pushevent).

JIRA might send messages whenever tickets have a status change: “ticket X on project Y exists in state ‘new’”. Travis might send messages with test results: “Test set X on arch Y for commit Z exists in state ‘passed’”. Regardless of the producer, the idea is that small, discrete messages are sent each time a new state is achieved.

If the idea of stative messages is too murky for your comfort, the [comparisons of pipeviz to other systems](Pipeviz-vs-Others#logging-vs-pipeviz-events-vs-states) might help.

## Daemon (and Semantics)

The pipeviz daemon receives messages from message producers, passes them through the semantic layer for interpretation, then stores and pushes results out to waiting frontend clients via websocket.

Eventually, the ‘semantic layer’ will become the fourth major area, but for now it’s inextricable from the daemon. The semantics are also the only part of this layer that anyone who isn’t a database nerd will really care about.

The semantic layer defines a few things:
* How information from the messages are split into discrete datum
* How these data are reconciled and integrated with what’s already known
* How these data are exposed for querying by the frontend

Basically, semantics are micro-schemas with attached logic - essentially a [Model](https://en.wikipedia.org/wiki/Domain_model).

The details of storage and processing don’t matter much more than the internals of any other database, but the following are good to keep in mind:

* While processing time can vary significantly, simple messages typically take less than 100 microseconds.
* Messages are stored in the order they are received, allowing us to recreate the state of the database at any point in time. This feature is colloquially known as “time travel.”

## Visualizations

TODO
