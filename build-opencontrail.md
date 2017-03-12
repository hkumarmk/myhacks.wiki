# Build Environment
Server OS: ubuntu 14.04

# Steps
* Install repo tool. Download it from [here](https://code.google.com/p/git-repo/)
* Install below packages
```
$ apt-get install make libxml2-utils git
```
* Create a sandbox
```
$ mkdir ~/contrail-build; cd ~/contrail-build
$ git config --global user.email hkumar@d4devops.org
$ git config --global user.name  hkumarmk
$ repo init -u git@github.com:Juniper/contrail-vnc
$ repo sync
```
* Install build dependencies
Refer tools/packages/debian/contrail/debian/control file for full list of build dependencies.

```
$ apt-add-repository ppa:opencontrail/ppa
$ apt-get install -y autoconf automake bison debhelper flex libcurl4-openssl-dev libexpat-dev libgettextpo0 libprotobuf-dev libtool libxml2-utils make protobuf-compiler python-all python-dev python-lxml python-setuptools python-sphinx ruby-ronn scons unzip vim-common libsnmp-python libipfix-dev librdkafka-dev librdkafka1 libboost-dev libboost-chrono-dev libboost-date-time-dev libboost-filesystem-dev libboost-program-options-dev libboost-python-dev libboost-regex-dev libboost-system-dev libcurl4-openssl-dev google-mock libgoogle-perftools-dev liblog4cplus-dev libtbb-dev libhttp-parser-dev libxml2-dev libicu-dev cmake libzookeeper-mt2
```
* get some of the cassandra drivers from datastax repo

```
$ wget http://downloads.datastax.com/cpp-driver/ubuntu/14.04/dependencies/libuv/v1.8.0/libuv_1.8.0-1_amd64.deb
$ wget https://downloads.datastax.com/cpp-driver/ubuntu/14.04/cassandra/v2.2.0/cassandra-cpp-driver-dev_2.2.0-1_amd64.deb
$ wget https://downloads.datastax.com/cpp-driver/ubuntu/14.04/cassandra/v2.2.0/cassandra-cpp-driver_2.2.0-1_amd64.deb

$ dpkg -i *.deb
```
* Install/download some of the third party packages/sources required. There is one script provided in third_party/fetch_packages.py use that script

```
$ python third_party/fetch_packages.py
```
* run scons from sandbox directory

```
$ scons -j ${JOBS_COUNT:-$(grep -c processor /proc/cpuinfo || echo 1)}
```

* Bunch of failures and had to install below packages
```
$ apt-get install -y autoconf automake bison debhelper flex cmake libcurl4-openssl-dev libexpat-dev libgettextpo0 libprotobuf-dev libtool libxml2-utils lsb-release make protobuf-compiler python-all cmake javahelper ant default-jdk libcommons-codec-java libhttpcore-java liblog4j1.2-java nodejs
```
* Build packages
```
$ make -f packages.make all
```

# Reference
* https://fpy.cz/building-opencontrail.html
* https://github.com/Juniper/contrail-packages
* https://github.com/Juniper/contrail-packaging
* https://juniper.github.io/contrail-vnc/README.html
