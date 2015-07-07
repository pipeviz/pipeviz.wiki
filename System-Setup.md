# Setup on a Debian minimal install

## Get common system tools
These aren't specific to Go or Pipeviz; they're common tools that aren't included in the Debian minimal install that these instructions rely on having installed.

`apt-get update`

`apt-get install vim sudo wget`

## Add a user 
Adding a user so Pipeviz can run as something other than root.

`adduser demo`

`adduser demo sudo`

`su -l demo`

## Get Pipeviz-specific tools

`sudo apt-get install git make`

## Install Golang
Full Go installation documentation is available at https://golang.org/doc/install

`wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz`

`sudo tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz`

## Setup the Gopath
Go requires that your code be organized in a specific way within a workspace. The `gopath` specifies where that workspace is located. See https://golang.org/doc/code.html for a full discussion of how to write code for Go.

`echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc`

`echo 'export GOPATH="$HOME/go"'  >> ~/.bashrc`

`echo 'export PATH="$PATH:$GOPATH/bin"'  >> ~/.bashrc`

`source ~/.bashrc`

`mkdir -p $GOPATH/src`

`cd $GOPATH/src`

## Get Pipeviz

`mkdir -p github.com/tag1consulting`

`git clone git@github.com:tag1consulting/pipeviz github.com/tag1consulting/pipeviz`

`go get -u -f github.com/tag1consulting/pipeviz`

`cd github.com/tag1consulting/pipeviz`

`make; make install`

## Get Pipeviz dependencies

`sudo apt-get install nodejs-legacy npm`

`sudo npm install -g bower`

`cd webapp`

`bower install`

## Start pipeviz

`cd $GOPATH/src/github.com/tag1consulting/pipeviz`

`pipeviz -b`

Visit http://localhost:8008
This initial instance will be blank until it is fed messages

## Feed it messages
Open a new shell and feed messages to Pipeviz. `pvutil --help` will give you a list flags.

`pvutil fixr $GOPATH/src/github.com/tag1consulting/pipeviz/fixtures/realistic/ -t http://localhost:2309 `


# I tried the following in order in a fresh CentOS 7 install and it worked well

`yum install install -y wget git vim make epel-release`

`yum install -y nodejs npm`

`npm install -g bower`

`wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz`

`tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz`

`adduser demo`
## Change to a non-privileged user
`su -l demo`

`echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc`

`echo 'export GOPATH="$HOME/go"' >> ~/.bashrc`

`echo 'export PATH="$PATH:$GOPATH/bin"' >> ~/.bashrc`

`source ~/.bashrc`

`mkdir -p $GOPATH/src`

`cd $GOPATH/src`

`mkdir -p github.com/tag1consulting`

`git clone git@github.com:tag1consulting/pipeviz github.com/tag1consulting/pipeviz`

`go get -u -f github.com/tag1consulting/pipeviz`

`cd github.com/tag1consulting/pipeviz`

`go build .`

`make; make install`

`cd webapp`

`bower install --allow-root`

`cd $GOPATH/src/github.com/tag1consulting/pipeviz`

`pipeviz -b`