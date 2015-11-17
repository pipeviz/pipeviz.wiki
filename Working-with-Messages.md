Once a pipeviz daemon is running and a browser is pointed to the webapp, it’s time to send in some messages. There are two basic approaches: instrument some real systems and point them at your daemon, or send in fixture messages - pre-written series of messages that tell a particular story - as a simulation.

You can mix real data with fixtures in whatever way helps your development goals. If you’re working on viz, most of your use cases will probably be covered by fixtures. If you’re working on a message producer, you’ll want messages to come from the code you’re working on, though you may want to supplement with fixtures.

If all input data for your development purposes comes from from message fixtures, then there’s no need for persistence. You can safely run pipeviz with `--mlog-storage=memory`, and starting from an empty dataset will be as simple as restarting the daemon.

# Fixtures

Fixtures are kept under the [fixtures](https://github.com/pipeviz/pipeviz/tree/master/fixtures) subdirectory. Each subdirectory therein contains a set of fixtures that, when sent in order to a pipeviz daemon, tell some coherent story.

Fixture sets are generally designed to work provide the data needed for one visualization, though may be useful for more than one.

## Reading in fixtures (pvutil fixr)

`pvutil` contains a tool called `fixr`, which facilitates work with fixtures. Its simplest behavior is to read in a set of fixtures and send them along to a pipeviz daemon. For example, when run from the root of the pipeviz repository, this will send all the message fixtures under `fixtures/realistic` to a local daemon listening on the default port:

```
pvutil fixr fixtures/realistic
```

By default, this will be done as a batch (non-interactively). But if `-p` or `--prompt` is passed, then the contents of each message will be displayed before sending, and the user will be given the option to skip individual messages as desired.

## Generating new fixtures

This behavior is not yet implemented, but [the plan](https://github.com/pipeviz/pipeviz/issues/219) is to allow `pvutil fixr` to extract fixtures from a running mlog into a fixtures directory.
