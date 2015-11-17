The pipeviz ecosystem ecosystem has three major areas (Four, actually, though it looks like three right now):

* Message Producers
* Daemon (and Semantics)
* Visualizations

These areas correspond directly with the flow of data through the system. As such, the best way to understand the basic way a pipeviz system works is to look at a flow diagram:

![High-level diagram of pipeviz flow](pipeviz-flow.png)

Let’s break down each area a little more.

## Message Producers

Message producers encode information about the state of their world into JSON messages, and send them over HTTP to a pipeviz daemon. In general, the idea is to instrument the software, tools, and other systems in your infrastructure to send these messages automatically as soon as they either achieve or observe some aspect of system state. Each message to pipeviz essentially is of the form, “The following states exist” (or “The following states no longer exist”). If that doesn’t make sense, the [comparisons of pipeviz to other systems](Pipeviz-vs-Others#events-vs-states-logging-vs-pipeviz) might help.

## Daemon (and Semantics)

## Visualizations
