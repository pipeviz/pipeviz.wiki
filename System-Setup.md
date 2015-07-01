With a fresh install of Debian, I did the following to get Pipeviz set up.

`apt-get update`
`apt-get install wget git`

`# Install go`
`wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz`
`sudo tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz`
`# As root`
`echo 'export PATH=$PATH:/usr/local/go/bin' >> /etc/profile`
`source /etc/profile `

`echo 'export GOPATH="/home/melissa/go"'  >> ~/.bashrc`
`echo 'export PATH="$PATH:$GOPATH/bin"'  >> ~/.bashrc`
`source ~/.bashrc`

`mkdir -p $GOPATH/src`
`cd $GOPATH/src`
`mkdir -p github.com/tag1consulting`
`git clone git@github.com:tag1consulting/pipeviz github.com/tag1consulting/pipeviz`
`go get -u -f github.com/tag1consulting/pipeviz`
`cd github.com/tag1consulting/pipeviz`
`go build .`
`make; make install`

`sudo apt-get install nodejs-legacy npm`
`sudo npm install -g bower`
`cd webapp`
`bower install`
`cd $GOPATH/src/github.com/tag1consulting/pipeviz`

`pipeviz`

`# In a new shell`

`pvutil fixr $GOPATH/src/github.com/tag1consulting/pipeviz/fixtures/realistic/ -t http://localhost:2309 `
