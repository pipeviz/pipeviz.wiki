Welcome - we're thrilled you're interested in contributing to pipeviz! This part of the wiki is dedicated to making contributing a breeze.

Hacking on pipeviz does require an understanding how its parts fit together. If you haven't already seen it, or need a refresher, take a peek at the [[architectural overview|System architecture]]. The architecture is important, because depending on which area you want to work on - message producers, semantics/daemon, or visualizations - your setup needs and workflow will vary.

If you're working on visualizations, you can avoid setting up Go entirely by using [[precompiled pipeviz binaries|https://github.com/pipeviz/pipeviz/releases]]: grab the latest. Put those three binaries (`pipeviz`, `pvutil`, `pvproxy`) somewhere handy, then skip down to the [front end setup](#frontend-setup) section.

If you’re working on message producers, you can also use precompiled binaries, or you can go a step further and use Docker. All you’ll need is whatever dependencies the particular producer you’re working on has. We currently have producers written in Go, Python, and PHP. If you plan to use Docker, skip ahead to [that section](#docker); if you’re using the binaries, you’ll also need to [set up the front end](#frontend-setup) in order to see the fruits of your message-producing labor.

If you're working on semantics or the engine itself, then you’ll have to set up everything, starting with a properly configured local Go environment.

## Go Setup

### Go and pipeviz environment
Setting up Go is pretty straightforward for most environments. We require Go version >=1.5; almost all other dependencies will be grabbed automatically by the `make` process. [These instructions](http://www.golangbootcamp.com/book/get_setup) should get your Go environment up and running. Make sure to set `$GOPATH` and add `$GOPATH/bin` to your `$PATH`, as it recommends!

The only other requirement now is to [install glide](https://github.com/Masterminds/glide#instal://github.com/Masterminds/glide#install), the Go package manager pipeviz uses. You’ll also need to set `$GO15VENDOREXPERIMENT=1` for `glide` to work correctly.

With Go in place, the next step is to download and install pipeviz. Because your goal is to contribute to pipeviz, we're going to avoid the typical way of getting a Go project (`go get github.com/pipeviz/pipeviz`) as that will clone over HTTPS, and you probably want to use SSH. Here's what to do instead:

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
We're now ready to install pipeviz. From the root of the repository, run:

```
make && make install
```

This will install three binaries into `$GOPATH/bin`: `pipeviz`, `pvutil`, and `pvproxy`. Each provides help output, accessible by passing the `--help` flag. Whenever you change Go files (or a schema file that’s used to generate Go code), running `make install` will rebuild and reinstall all three.

## Front end setup

To set up the front end webapp, clone the repository:
```
git clone git@github.com:pipeviz/webapp
```

If you’re not hacking on visualizations, you’re done. If you are, you should run `npm install` from the root to gather dependencies, and then optionally `npm run build-dev` to set up browserify to automatically regenerate bundles on any filesystem changes.

Note that this setup is uncomplicated right now because the pipeviz daemon still acts as the httpd to serve the front end app. We plan to break that coupling soon, at which point front end setup will likely entail running a node.js server.

## Running Pipeviz

With a pipeviz binary and the javascript from the webapp repository, you’re now ready to start the pipeviz daemon. There are a number of parameters, but only the `--webapp-dir` is absolutely necessary: you must point it to the `public` subdirectory of the webapp repository. If the webapp repository is at /path/to/webapp, this is how you should start pipeviz:

```
pipeviz --webapp-dir=/path/to/webapp/public
```

Keep in mind that pipeviz generates considerable logging output, so it's probably best to dedicate a terminal tab/window to it.

By default, pipeviz will create an `mlog.bolt` file in your current working directory. You can pass `--data-dir` to change the directory where the file is placed:

```
pipeviz --webapp-dir=/path/to/webapp/public --data-dir=/path/to/datadir
```


The `mlog.bolt` file is the persistent store containing all messages received, in order. If you kill and restart the daemon, it will reread the messages stored in this file and return to the state it was in before you killed it. To clear the log, kill the daemon and `rm mlog.bolt`. 

If your development workflow has no need of persistence, you can instruct pipeviz to write the mlog to volatile memory instead:

```
pipeviz --webapp-dir=/path/to/webapp/public --mlog-storage=memory
```

### Docker

We maintain both a Debian and a Fedora Docker image on [Docker Hub](https://hub.docker.com/r/pipeviz/pipeviz). Documentation for getting those containers up and running are kept there. There's no compelling reason to choose one distribution over another.

To set up Docker, see the [Get Started](https://docs.docker.com/mac/started/) link on https://docs.docker.com. Be sure to choose the directions for your operating system.


### Next Steps

Whether you’re running a self-compiled or downloaded binary, or are running through Docker, once your daemon is up and running, point your browser to http://localhost:8008 (by default), and you’re done with setup!

Next up: getting data into the system by [[sending some messages|Working with Messages]].

