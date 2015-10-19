A _design program_ expresses a project's constraints and guidelines. This document excludes practical (e.g. financial) constraints, but aims to include all others.

Not all of these constraints are necessarily met right now - but they are the goal.

## High-level constraints
* The project must always consider two user types: those reporting the state of the world (writers) via messages, and those seeing what has been reported (readers).
* Writers, or "message producers," **should** be able to write successfully using only the information they have readily available, and **must** be able to do so without needing to read from the datastore.
* Readers **should** focus strictly on reporting and visualizing information for its users (typically, humans). To any extent that they also act as writers, they **must** obey the same constraints: messages should not have the goal of simply manipulating a report's appearance, but must describe some proper state.
* Following from the previous, designs should treat writers and readers as separate users, separate APIs, separate concepts. Clients may act as both, but they must work out how to exist comfortably under both paradigms.

## Writer/Message producer constraints
* Message production should be language agnostic.
* Messages should describe some state that has either been achieved or been observed.
* Messages should be sent by an actor as close as possible to (ideally, within) the system achieving or observing the state.
* Messages must conform to a schema.
* Schemas should change as little as possible, though their interpretation may change.
* Messages should indicate the producer's identity and sense of time.
* Above all else, message producers should be written with a a strong understanding of the unique or semi-unique identifiers they use.

## Engine constraints
* Each incoming message must receive a serial identifier, and include that identifier in the acknowledgement of the write. (Atomicity & Durability of ACID)
* Within any given running engine, the set of assigned and reported serial identifiers must be totally ordered.
* Any executable (i.e., compiled) instance of the engine must include an embedded, immutable logic set with which to interpret messages.
 * The logic set must be the sole arbiter for determining valid inputs, and transforming inputs into stored state.
 * For each possible logic set, it must be possible to deterministically assign a unique identifier.
 * If there exist two distinct but functionally identical logic sets, it is NOT required that they have the same unique identifier.
 * This identifier should be available for inclusion in all communications from the engine.
* The combination of unique logic set and unique message set must be sufficient to construct the system's data state at any serial message identifier.
* Each datum in the system must be trackable back to the serial message identifier that induced it.
* Given a particular unique logic set, the same logical function `t` must always be used to transform a given message `m` into a logic instruction set `l`, and that instruction set must always be the same: `t(m) -> l`.
 * The transformation `t` is surjective; for a different message `n` where `t` is still the correct function, `t(n) = l` is acceptable.
* For any given logic instruction set `l` and initial data state `x`, the application of those instructions to the data `l(x)` must be idempotent: `l(l(x)) = l(x)`.
* The engine must compute a delta for each state change it undergoes.
* The engine must provide a composable mechanism for read-only querying of its data.
* The engine must be able to answer read-only queries either with a full result set, or as a delta from the result set of the query when performed against the preceding serial identifier (a delta result set).

## Visualization/Frontend client constraints
* All clients should be clearly designed as EITHER realtime or non-realtime. The former should be preferred if the use case is ambiguous.
* All clients must either operate at a single snapshot in time, or across a time range.
* Realtime clients should designate a base query that circumscribes the overall set of results in which they are interested.
* Realtime clients must be able to process both full result sets and delta result sets.
* Where feasible and appropriate, visualization clients should seek to establish a common visual language.
* All clients must provide addressable endpoints for navigable substates.