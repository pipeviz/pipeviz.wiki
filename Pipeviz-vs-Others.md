Pipeviz is a bit different from most other tools in common usage by today’s software engineers. We’ve compiled some comparisons to other, more familiar types of systems to make it easier to wrap your head around pipeviz.

### Logging vs. pipeviz (Events vs. States)

If you look at pipeviz from the input (message producer) end, the comparison it immediately invites is to logging, and log aggregation systems like logstash or splunk. Pipeviz messages and logging messages share a lot:

* **Source**: Running processes will emit log data as things happen during normal (or abnormal) execution. Pipeviz messages may, and often should, be emitted in the same way.
* **Timing**: Both logging and pipeviz messages are typically sent immediately after something notable has happened.
* **Atomicity**: Both logging and pipeviz messages are standalone bundles of information. The expectation is that the system receiving the messages makes sense of them by looking at the sum total of messages.
* **Context-free**: Both logging and pipeviz messages are sent with only information available on-hand, without regard for the state of the recipient. The only exception for pipeviz is doing occasional cleanup.

What makes all the difference, however, is that logging has no guaranteed structure and is most typically used to report events. Pipeviz have a semi-guaranteed messages structure, and deal exclusively with states.

Events are quite different from states. Events are a perspective on something happening at a moment in time, with no intrinsic guarantee as to their lifetime. States, however, do have lifetimes; they exist, and we assume they continue to exist in the same state until we find out otherwise.

Oftentimes, events logged by a system may describe some kind of state. For example, one can imagine a package manager logging an event of this flavor:

> Package X was installed at version Y on machine Z.

That this is an event is clear from the structure of the sentence: the verb is “install”, which is [telic](https://en.wikipedia.org/wiki/Telicity) (an action with a definite end), and we presume the installation to be complete. Contrast this with a state-oriented description of the same information:

> There is a package X at version Y on machine Z.

The focus is no longer on an event that brought about some state. Rather, it is entirely on the existence of the state itself (the verb is “to be”). The difference is subtle, but has far-reaching implications.

In one sense, the stative expression is simpler: the concept of ‘installation’ is gone, and with it the implicit partitioning of time into “before,” “during,” and “after” the installation action. The partition collapses to binary: either the package exists on the machine, or it doesn’t. Fewer concepts and time partitions certainly does make things simpler.

In another sense, though, the stative expression is more complex because it shifts focus to a harder class of question. With the event, existence of ‘package X’ and ‘machine Z’ tend to just be assumed - after all, how could the event have happened without them? Thus, we don’t worry too much about these things. But when existence is brought front and center, questions immediately arise: *“how long has it existed?”*, *“how does its existence relate to the existence of other things?”*, and *“what does its existence in pipeviz mean about the existence of a real thing in the world?”*, for example.

These questions are harder, but they must be confronted in order for logical inference to make any sense. And logical inference is *what pipeviz is all about*: logical combining a bunch of tiny pieces of information about particular states into the larger picture of what is happening in your infrastructure as a whole. This may sound familiar; yes, it’s mostly correct to classify pipeviz as an [expert system](https://en.wikipedia.org/wiki/Expert_system).

### Time series vs. pipeviz (Identity and Idempotence)


### REST/HATEOAS vs. pipeviz (Declaration vs Manipulation)
