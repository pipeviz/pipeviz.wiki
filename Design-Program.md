A _design program_ expresses a project's constraints. This document excludes practical (e.g. financial) constraints, but includes others.

## High-level constraints
* The project must always consider two user types: those reporting the state of the world (writers) via messages, and those seeing what has been reported (readers).
* Writers **should** be able to write successfully using only the information they have readily available, and **must** be able to do so without needing to read from the datastore.
* Readers **should** focus strictly on reporting and visualizing information for its users (typically, humans). To any extent that they also act as writers, they **must** obey the same constraints: messages should not have the goal of simply manipulating a report's appearance, but must describe some proper state.
* In keeping with the previous, writers and readers should be considered disjoint, though they may not necessarily be.

