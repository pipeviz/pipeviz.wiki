Welcome - we're thrilled you're interested in contributing to pipeviz! This part of the wiki is dedicated to making contributing a breeze.

Hacking on pipeviz does require an understanding how its parts fit together. If you haven't already seen it, or just need a refresher, take a peek at the [[architectural overview|System architecture]]. The architecture is important, because depending on which area you want to work on - message producers, semantics/daemon, or visualizations - your setup needs and workflow will vary.

If you're working on visualizations, you can avoid setting up Go entirely by just using [[precompiled pipeviz binaries|https://github.com/pipeviz/pipeviz/releases]] - just grab the latest. Put those three binaries (`pipeviz`, `pvutil`, `pvproxy`) somewhere handy, then skip down to the [frontend setup](#Frontend Setup) section.

If you’re working on message producers, you can also use precompiled binaries, or you can go a step further and use Docker. All you’ll need is whatever dependencies the particular producer you’re working on has. We currently have producers written in Go, Python, and PHP. If you use Docker, skip ahead to [that section](#Docker); if you use the binaries, you’ll also need to [set up the frontend](#Frontend Setup) in order to see the fruits of your message-producing labor.

If you're working on semantics or the engine itself, then you’ll have to set up everything, starting with a properly configured local Go environment.

## Go Setup

### Go and pipeviz environment
Setting up Go is pretty straightforward for most environments. Our only requirement is Go version >=1.5; all other dependencies will be grabbed automatically by the `make` process. [These instructions](http://www.golangbootcamp.com/book/get_setup) should get your Go environment up and running. Make sure to set `$GOPATH` and add `$GOPATH/bin` to your `$PATH`, as it recommends!

With Go in place, you just need to download and install pipeviz. Because your goal is to contribute to pipeviz, we're going to avoid the typical way of getting a Go project (`go get github.com/pipeviz/pipeviz`) as that will clone over HTTPS, and you probably want to use SSH. Here's what to do instead:

```
mkdir -p $GOPATH/src/github.com/pipeviz
git clone git@github.com:pipeviz/pipeviz $GOPATH/src/github.com/pipeviz/pipeviz
cd $GOPATH/src/github.com/pipeviz/pipeviz
```

Again, since your goal is contributing, you need to add your fork. First fork the repository via Github's UI (if you haven't already), then add it as a remote. 

```
git remote add mine git@github.com:<your username>/pipeviz
```

Go's build system requires alignment between import statements and directory structures, so your fork *must* cohabitate with upstream in the same repository like this; you can't just clone your fork to anywhere and have builds work.

### Pipeviz installation
We're now ready to install pipeviz. From the root of the repository, simply run:

```
make install
```

This will install three binaries into `$GOPATH/bin`: `pipeviz`, `pvutil`, and `pvproxy`. Each provides help output, accessible by passing the `--help` flag. Whenever you change Go files (or a schema file that’s used to generate Go code), simply running `make install` will rebuild and reinstall all three.

## Frontend Setup



## Running Pipeviz

Great - you're now ready to kick off the pipeviz daemon!

By default, this will create an `mlog.bolt` file in your current working directory. This is the persistent storage for all the messages you send in. If you kill and restart the server, it will reread the messages stored in this file and come right back up to date. If you want to clear out all data and start from scratch, simply `rm mlog.bolt`.

Keep in mind that pipeviz generates considerable logging output, so it's probably best to just just dedicate a terminal tab/window to it. There is also no internally-implemented daemonization behavior (as is typical for Go apps). That’s up to the caller; if you want a long-running instance, either `screen` or `nohup` and `&` are your friends. This shouldn’t be a concern for development purposes, particularly because pipeviz is *very* careful about data management; you can safely kill a running pipeviz process with great prejudice, then restart it anytime later on and pick up exactly where you left off.

### Docker

We maintain both a Debian and a Fedora Docker image on [Docker Hub](https://hub.docker.com/r/pipeviz/pipeviz).  Unless you're working on a platform-specific message producer, there's no compelling reason to choose one over another.

To set up Docker, see the [Get Started](https://docs.docker.com/mac/started/) link on https://docs.docker.com. Be sure to choose the directions for your operating system.

## Sending Messages
