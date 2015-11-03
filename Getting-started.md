Welcome - we're thrilled you're interested in contributing to pipeviz! This part of the wiki is dedicated to making contributing a breeze.

Hacking on pipeviz does require understanding how its parts fit together. If you haven't already seen it, or just need a refresher, take a peek at the [architectural overview](High-level architectural overview). The architecture is important, because depending on which area you want to work on - message producers, semantics/daemon, or visualizations - your setup needs and workflow may vary a bit.

If you're working on message producers or visualizations, you're probably fine to operate using Docker. If you're working on semantics or the engine, or don't want to use Docker, then you need to do the full setup yourself. (Don't worry, it's not that bad).

## Full setup

- Go version >= 1.4
- node.js + npm

The simplest setup involves

Setting up a local Go environment oughtn't be too difficult; [These instructions](http://www.golangbootcamp.com/book/get_setup) should get you there. Make sure you set your `$GOPATH` and update your `$PATH` with the `$GOPATH/bin` directory, as it recommends!


