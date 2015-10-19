A _design program_ expresses a project's constraints. This document excludes practical (e.g. financial) constraints, but aims to include all others.

## High-level constraints
* The project must always consider two user types: those reporting the state of the world (writers) via messages, and those seeing what has been reported (readers).
* Writers, or "message producers," **should** be able to write successfully using only the information they have readily available, and **must** be able to do so without needing to read from the datastore.
* Readers **should** focus strictly on reporting and visualizing information for its users (typically, humans). To any extent that they also act as writers, they **must** obey the same constraints: messages should not have the goal of simply manipulating a report's appearance, but must describe some proper state.
* Following from the previous, designs should treat writers and readers as separate users, separate APIs, separate concepts. Clients may act as both, but they must work out how to exist comfortably under both paradigms.

## Message producer constraints
* Message production should be language agnostic.
* Messages should describe some state that has either been achieved or been observed.
* Messages should be sent by an actor as close as possible to (ideally, within) the system achieving or observing the state.
* Messages should conform to a schema. (TBD: in whole? in part? static or dynamic? on failure/non-conformance?)
* Schemas should change as little as possible, though their interpretation may change.
* Messages should indicate the producer's identity and sense of time.
* Above all else, message producers should be written with a a strong understanding of the unique or semi-unique identifiers they use.

## Engine constraints
* Incoming messages must be assigned a serial identifier and persisted, prior to acknowledging the write, such that a datastore's message set has a strict total order. (The datastore must be serializable)
* All message interpretation must be idempotent.
* The engine must include an embedded, immutable semantic system (and corresponding logic set) with which to interpret messages.
* The combination of embedded logic and message set must be sufficient to reconstruct the overall state of the data at any message serial identifier.
* There must be a means of assigning a unique identifier to each possible logic set, and that identifier must be readily available both internally and externally.
* Each atomic element of state in the system must be trackable back to the message identifier that induced it.