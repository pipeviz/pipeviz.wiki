Welcome - we're thrilled you're interested in contributing to pipeviz! This part of the wiki is dedicated to making contributing a breeze.

Hacking on pipeviz does require understanding how its parts fit together. If you haven't already seen it, or just need a refresher, take a peek at the [[architectural overview|High-level architectural overview]]. The architecture is important, because depending on which area you want to work on - message producers, semantics/daemon, or visualizations - your setup needs and workflow may vary a bit.

If you're working on message producers or visualizations, you're probably fine to just use Docker. If you're working on semantics or the engine, or don't want to use Docker, then you need to do the full setup yourself. (Don't worry, it's not that bad).

## Full setup

### Go environment
The only thing you are certain to need is Go itself, version >= 1.5, and a properly configured Go environment. [These instructions](http://www.golangbootcamp.com/book/get_setup) should get you there; make sure to set `$GOPATH` and add `$GOPATH/bin` to your `$PATH`, as it recommends!

With Go in place, you just need to download and install pipeviz. Because your goal is to contribute to pipeviz, we're going to avoid the typical way of getting a Go project (`go get github.com/pipeviz/pipeviz`) as that will clone over HTTPS, and you probably want to use SSH. Here's what to do instead:

```
mkdir -p $GOPATH/src/github.com/pipeviz
git clone git@github.com:pipeviz/pipeviz $GOPATH/src/github.com/pipeviz/pipeviz
cd $GOPATH/src/github.com/pipeviz/pipeviz
```

Again, since your goal is contributing, we need to add your fork. So, fork the repository via Github's UI (if you haven't already), then add it as a remote. 

```
git remote add mine git@github.com:<your username>/pipeviz
```

Go's build system requires alignment between import statements and directory structures, so you have to colocate your fork with the main repo like this; you can't just clone your fork to anywhere and have it work.

There's a bit more to do if you're [[hacking on the frontend|Frontend-development]] or [[on message producers|Message-producer-development]]. In both cases, though, you'll also need to install pipeviz itself.

### Installation
We're now ready to install pipeviz. From the root of the repository, simply run:

```
make gen && make install
```

This will install three binaries into `$GOPATH/bin`: `pipeviz`, `pvutil`, and `pvproxy`. Each provides help output, accessible by passing the `--help` flag. If you make any changes to Go files, then simply running `make install` should be sufficient to recreate the appropriate binaries.

You're now ready to run `pipeviz`! By default, this will create an `mlog.bolt` file in your current working directory. This is the persistent storage for all the messages you send in. If you kill and restart the server, it will reread the messages stored in this file and come right back up to date. If you want to clear out all data and start from scratch, simply `rm mlog.bolt`.

Keep in mind that pipeviz generates considerable logging output, and has no internal option to daemonize; it leaves that to the caller, for now, so `nohup` and `&` are your friends. For development purposes, it's probably best to just just dedicate a terminal tab/window to it.

## Docker

We maintain both a Debian and a Fedora Dockerfile. Unless you're working on a platform-specific message producer, there's no compelling reason to choose one over another.

To set up Docker, see the [Get Started](https://docs.docker.com/mac/started/) link on https://docs.docker.com. Be sure to choose the directions for your operating system.

Each Pipeviz Dockerfile contains the commands you need in the comments at the top of the file.