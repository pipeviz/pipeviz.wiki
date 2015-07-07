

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