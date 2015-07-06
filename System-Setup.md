# Setup on a fresh installation of Debian

## Pre-setup on Debian minimal install

`apt-get update`

`apt-get install vim sudo`

`adduser demo`

`adduser demo sudo`

`su -l demo`

## Get tools

`sudo apt-get install wget git vim make`

## Install Golang

`wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz`

`sudo tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz`

## Setup the Gopath
`echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc`

`echo 'export GOPATH="$HOME/go"'  >> ~/.bashrc`

`echo 'export PATH="$PATH:$GOPATH/bin"'  >> ~/.bashrc`

`source ~/.bashrc`

`mkdir -p $GOPATH/src`

`cd $GOPATH/src`

## Get pipeviz

`mkdir -p github.com/tag1consulting`

`git clone git@github.com:tag1consulting/pipeviz github.com/tag1consulting/pipeviz`

`go get -u -f github.com/tag1consulting/pipeviz`

`cd github.com/tag1consulting/pipeviz`

`go build .`

`make; make install`

## Get nodejs, npm, and bower

`sudo apt-get install nodejs-legacy npm`

`sudo npm install -g bower`

`cd webapp`

`bower install`

# Start pipeviz

`cd $GOPATH/src/github.com/tag1consulting/pipeviz`

`pipeviz -b`

# In a new shell, get feed in messages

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