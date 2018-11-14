```
https://github.com/Lusitaniae/apache_exporter

1 Set up golang environment
First, you need to install Go if you haven’t yet:
$ sudo apt-get install golang

2 Go needs to know where your Go workspace is so it can install packages, and you need to set that manually. I just  created a subdirectory in my home directory, but you can put this wherever you want.
$ mkdir ~/go

3 go get needs you to set an environment variable called GOPATH to point to your workspace, so put this in your .bashrc or equivalent:
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin

4 The GOROOT variable points to the location the Go tools are installed - if you didn’t install them to a custom location, you don’t have to set this manually.
Reload your config with the new environment variables by running
$ source ~/.bashrc

5 Now you should be ready to install the Apache exporter:
$ go get github.com/neezgee/apache_exporter

6 build go scripts
cd ~/go/src/github.com/neezgee/apache_exporter
dep ensure -vendor-only
go build -o apache_exporter .


7 First create a soft link to the exporter in /usr/bin/:
$ sudo ln -s ~/go/bin/apache_exporter /usr/bin

8 Then, create an Upstart configuration file named /etc/init/apache_exporter.conf with the following contents:
start on startup

script
    /usr/bin/apache_exporter
end script

9 Now Apache Exporter is available as a service, and you can start it using
$ sudo service apache_exporter start

10 然后设置httpd.conf
ExtendedStatus On
<Location "/server-info">
    SetHandler server-info
</Location>

<Location "/server-status">
    SetHandler server-status
</Location>

11 重启后， 访问http://localhost/server-status

12 然后执行如下命令
apache_exporter -scrape_uri "http://localhost/server-status/?auto"

13 访问http://192.168.135.111:9117/metrics