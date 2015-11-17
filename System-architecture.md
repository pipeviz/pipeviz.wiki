The pipeviz ecosystem ecosystem has three major areas (Four, actually, though it looks like three right now):

* Message Producers
* Daemon (and Semantics)
* Visualizations

These areas correspond directly with the flow of data through the system. As such, the best way to understand the basic way a pipeviz system works is to look at a flow diagram:

![High-level diagram of pipeviz flow](pipeviz-flow.png)

Let’s break down each area a little more.

## Message Producers

Message producers encode information about the state of their world into JSON messages, and send them over HTTP to a pipeviz daemon. In general, the idea is to instrument the software, tools, and other systems in your infrastructure to send these messages automatically as soon as they either achieve or observe some aspect of system state. 

This approach is a bit different than many other tools in the devops world. On the one hand, the atomicity and frequency of messages, as well as distributed responsibility for creating them, is most analogous to logging; that the messages are all ultimately sent to a single pipeviz daemon seems similar to syslog. However, logging generally deals with some kind of ‘event’ - a notable point being hit in the logic, a network connection initiated, etc. But pipeviz does not deal in events - it deals in *states*.

### Thinking in states

Events are quite different from states. The former are a perspective on something happening at a moment in time, with no intrinsic guarantee as to their lifetime. In general, they’re ephemeral. The latter, however, do have lifetimes; they exist, and we assume they continue to exist in that state until something tells us otherwise.

Oftentimes, the events logged by a system may describe some kind of state. For example, one can imagine a package manager logging an event with this flavor:

> Package X was installed at version Y on machine Z.

That this is an event is clear from the structure of the sentence: the verb is “install”, which is [telic](https://en.wikipedia.org/wiki/Telicity) (an action with a definite end), and we presume the installation to be complete. Contrast this with a state-oriented description of the same information:

> There is a package X at version Y on machine Z.

The focus is no longer on an event that brought about some state. Rather, it is entirely on the existence of the state itself (the verb is “to be”). The difference is subtle, but has far-reaching implications.

In one sense, the stative description is simpler: the concept of ‘installation’ is gone, and with it the implicit partitioning of time into “before,” “during,” and “after” the installation action. The partition collapses to binary: either the package exists on the machine, or it doesn’t. Cutting out a concept and partitioning time less does make things simpler. It also suggests the way that pipeviz is really designed to operate: by combining together knowledge about the existence of particular individual states into a bigger picture of what exists in your infrastructure as a whole.

