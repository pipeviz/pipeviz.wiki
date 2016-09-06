Pipeviz is a bit different from most other tools in common usage by today’s software engineers. It's a class of [expert system](https://en.wikipedia.org/wiki/Expert_system). We’ve compiled some comparisons to other, more familiar types of systems to make it easier to wrap your head around pipeviz. Note that pipeviz is generally intended to *complement* what's described here, not *replace* it. 

### Logging vs. pipeviz (Events vs. States)

If you look at pipeviz from the input (message producer) end, the comparison it immediately invites is to logging, and log aggregation systems like logstash or splunk. Pipeviz messages and logging messages share a lot:

* **Source**: Running processes will emit log data as things happen during normal (or abnormal) execution. Pipeviz messages may, and often should, be emitted in the same way.
* **Timing**: Both logging and pipeviz messages are typically sent immediately after something notable has happened.
* **Atomicity**: Both logging and pipeviz messages are standalone bundles of information. The expectation is that the system receiving the messages makes sense of them by looking at the sum total of messages.
* **Context-free**: Both logging and pipeviz messages are sent with only information available on-hand, without regard for the state of the recipient.

What makes all the difference, however, is that logging has no guaranteed structure and is most typically used to report events. Pipeviz messages have a semi-guaranteed structure, and deal exclusively with states.

Events are quite different from states. Events are a perspective on something happening at a moment in time, with no intrinsic guarantee as to their lifetime. States, however, do have lifetimes; they exist, and we assume they continue to exist in the same state until we find out otherwise.

Oftentimes, events logged by a system may describe some kind of state. For example, one can imagine a package manager logging an event of this flavor:

> Package X was installed at version Y on machine Z.

It’s clear from the sentence structure that this is an event: the verb is “install”, and its tense and aspect indicate the installation is complete. Contrast this with a state-oriented description of the same information:

> There is a package X at version Y on machine Z.

The focus is no longer on an event that brought about some state. Rather, it is entirely on the existence of the state itself (the verb is “to be”). The difference is subtle, but has far-reaching implications.

In one sense, the stative expression is simpler: the concept of ‘installation’ is gone, and with it the implicit partitioning of time into “before,” “during,” and “after” the installation action. The partition becomes binary: either the package exists on the machine, or it doesn’t. Fewer concepts and time partitions certainly does make things simpler.

In another sense, though, the stative expression is more complex because it shifts focus to a harder class of question. With the event, existence of ‘package X’ and ‘machine Z’ tend to just be assumed - after all, how could the event have happened without them? Thus, we don’t worry too much about these things. But when existence is brought front and center, questions immediately arise. For example:

* *how long has it existed?*
* *how does its existence relate to the existence of other things?*
* *what does its existence in pipeviz mean about the existence of a real thing in the world?*

These questions are harder. But often enough, answering them is work we have to do anyway when analyzing logs, so it's worth pursuing them. It also lets us get directly at the meaty stuff that pipeviz is really all about: drawing inferences about **relationships between states**.

### Time series vs. pipeviz (Identity and Idempotence)

There's a lot of similarity between pipeviz and time series systems. Both are state-oriented. Both make time a first-class concept. Both try to build up a picture of a complex world from small, fragmentary input.

But they differ in at least one crucial respect: the main goal of a time series system is to capture **individual** states. This is based on an implicit assumption that it's either difficult or just unhelpful to measure the state precisely. In such cases, the best approach is clear: take many measurements, and use statistical techniques to approximate the state **over time**. Time series can store discrete, accurate measurements, of course, but the architecture of time series (columnar, time slabs, a notion of granularity, etc.) is optimized for high-volume writes and predictable bulk read patterns.

Pipeviz, on the other hand, deals with all its inputs as parts of a **whole**. There is no (native) notion of an approximate measurement, and pipeviz does not structure data in a way that's friendly to large-scale statistical analysis.

...(finish me, Boyer!)

Time series databases are great. They're designed to deal with the  allow you to deal with approximations and uncertainty in states over time. 

### REST/HATEOAS vs. pipeviz (Declaration vs Manipulation)
