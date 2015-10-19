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
* Messages must conform to a schema. (TBD: in whole? in part? static or dynamic? on failure/non-conformance?)
* Schemas should change as little as possible, though their interpretation may change.
* Messages should indicate the producer's identity and sense of time.
* Above all else, message producers should be written with a a strong understanding of the unique or semi-unique identifiers they use.

## Engine constraints
* Each incoming message must receive a serial identifier, and include that identifier in the acknowledgement of the write. (ACID's Atomicity & Durability)
* The set of assigned and reported serial identifiers must be totally ordered.
* Any executable (i.e., compiled) instance of the engine must include an embedded, immutable logic set with which to interpret messages.
 * The logic set must be the sole arbiter for determining valid inputs, and transforming inputs into stored state.
 * For each possible logic set, it must be possible to deterministically assign a unique identifier.
 * If there exist two distinct but functionally identical logic sets, it is NOT required that they have the same unique identifier.
 * This identifier should be available for inclusion in all communications from the engine.
* The combination of unique logic set and unique message set must be sufficient to construct the system's data state at any serial message identifier.
* Each datum in the system must be trackable back to the serial message identifier that induced it.
* Given a particular unique logic set, any given message `m` must always be transformed `t(m)` into the same instruction set `l`: `t(m) -> l`.
* For any given logical instruction set `l` and initial data state `x`, the application of those instructions to the data `l(x)` must be idempotent: `l(l(x)) = l(x)`.

## Visualization constraints