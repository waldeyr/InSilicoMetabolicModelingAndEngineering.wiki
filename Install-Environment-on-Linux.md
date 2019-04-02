## Install the environment on Fedora 26

### Dependencies

It only runs in Linux environments. 

The examples here were built for [Fedora Linux](https://getfedora.org/). We going to provide an Ubuntu tutorial as soon as possible.

#### Neo4J
* [Neo4J >=3.4](https://neo4j.com/download-center)

After download it, just extract the content to your favourite folder and start the database using the comand

`./neo4j start`

I a few seconds an interface will be available in your browser: http://localhost:7474/browser

Another way is to install Neo4J with rpm:

`cd /tmp && wget http://debian.neo4j.org/neotechnology.gpg.key && rpm --import neotechnology.gpg.key`

```
cat <<EOF>  /etc/yum.repos.d/neo4j.repo
[neo4j]
name=Neo4j Yum Repo
baseurl=http://yum.neo4j.org/stable
enabled=1
gpgcheck=1
EOF
```
`dnf install neo4j -y`

#### Python dependencies
* [Python >= 3.5](https://www.python.org/downloads/release/python-350/) - Python 3 programming language
* [Py2Neo](https://py2neo.org/v4/) - python driver and API for Neo4J:

`pip install py2neo`

`python3 -m pip install pip --upgrade`

`python3 -m pip install py2neo`

### Set up folders
`mkdir $HOME/sources`
`mkdir $HOME/mod-v0.7.0`
`sudo ln -s /usr/include/python3.7m /usr/include/python3.7`

### Downloads

`cd $HOME/sources`

`sudo dnf update`

`dnf install which nano git python3-devel python3-sphinx librsvg2-devel pango-devel openbabel-devel pdf2svg autoconf automake libtool boost-python3-devel gcc-c++ texlive-scheme-full texi2html texinfo wget -y`

`wget https://dl.bintray.com/boostorg/release/1.64.0/source/boost_1_64_0.tar.gz && tar -xf boost_1_64_0.tar.gz`

`wget -c https://graphviz.gitlab.io/pub/graphviz/stable/SOURCES/graphviz.tar.gz -O graphviz-2.40.1.tar.gz && tar -xf graphviz-2.40.1.tar.gz`

`git clone https://github.com/jakobandersen/perm_group.git`

`cd $HOME/sources/perm_group && git checkout v0.2 && cd $HOME/sources`

`git clone https://github.com/jakobandersen/graph_canon.git`

`cd $HOME/sources/graph_canon && git checkout v0.2 && cd $HOME/sources`

`git clone https://github.com/jakobandersen/mod.git`


## Boost 1.64.0
`cd $HOME/sources/boost_1_64_0/ && ./bootstrap.sh --prefix=$HOME/mod-v0.7.0 --with-python=/usr/bin/python3 && ./b2 -j 4 && ./b2 install`

## Graphviz
`cd $HOME/sources/graphviz-2.40.1 && ./configure --prefix=$HOME/mod-v0.7.0 --with-boost=$HOME/mod-v0.7.0 --with-python=/usr/bin/python3 && make -j 4 && make install`

## PermGroup
`cd $HOME/sources/perm_group && ./bootstrap.sh --prefix=$HOME/mod-v0.7.0 --with-python=/usr/bin/python3 && ./configure --prefix=$HOME/mod-v0.7.0 --with-boost=$HOME/mod-v0.7.0 && make -j 4 && make install`

## GraphCanon
`cd $HOME/sources/graph_canon && ./bootstrap.sh --prefix=$HOME/mod-v0.7.0 --with-python=/usr/bin/python3 && ./configure --with-perm_group=$HOME/mod-v0.7.0 --prefix=$HOME/mod-v0.7.0 --with-boost=$HOME/mod-v0.7.0 && make -j 4 && make install`

## MedØlDatschgerl
`cd $HOME/sources/mod && ./bootstrap.sh --prefix=$HOME/mod-v0.7.0 --with-python=/usr/bin/python3 && ./configure --prefix=$HOME/mod-v0.7.0 --with-boost=$HOME/mod-v0.7.0 --with-OpenBabel=/usr/include/openbabel-2.0 && make -j 4 && make install`