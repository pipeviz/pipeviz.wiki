# Setup on a Debian minimal install

## Install common system tools
These aren't specific to Go or Pipeviz; they're common tools that aren't included in the Debian minimal install that these instructions rely on having installed.

`apt-get update`

`apt-get install vim sudo wget`

## Add a user 
Add a user so Pipeviz can run as something other than root.

`adduser demo`

`adduser demo sudo`

`su -l demo`

## Install Pipeviz-specific tools

`sudo apt-get install git make`

## Install Golang
Full Go installation documentation is available at https://golang.org/doc/install

`wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz`

`sudo tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz`

## Set the Gopath
Go requires that your code be organized in a specific way within a workspace. The `gopath` specifies where that workspace is located. See https://golang.org/doc/code.html for a full discussion of how to write code for Go.

`echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc`

`echo 'export GOPATH="$HOME/go"'  >> ~/.bashrc`

`echo 'export PATH="$PATH:$GOPATH/bin"'  >> ~/.bashrc`

`source ~/.bashrc`

`mkdir -p $GOPATH/src`

`cd $GOPATH/src`

## Install Pipeviz

`mkdir -p github.com/tag1consulting`

`git clone git@github.com:tag1consulting/pipeviz github.com/tag1consulting/pipeviz`

`go get -u -f github.com/tag1consulting/pipeviz`

`cd github.com/tag1consulting/pipeviz`

`make; make install`

## Install Pipeviz dependencies

`sudo apt-get install nodejs-legacy npm`

`sudo npm install -g bower`

`cd webapp`

`bower install`

## Start pipeviz

`cd $GOPATH/src/github.com/tag1consulting/pipeviz`

`pipeviz -b`

Visit `http://localhost:8008` in a web browser. Th initial instance will be blank until it is fed messages.

## Feed it messages

Open a new shell and feed messages to Pipeviz. `pvutil --help` will give you a list of flags. Use -p for an interactive prompt.

`pvutil fixr $GOPATH/src/github.com/tag1consulting/pipeviz/fixtures/realistic/ -t http://localhost:2309 -p`
