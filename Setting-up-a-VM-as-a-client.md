The easiest way to connect to Rucio is to run a rucio client inside of a docker container. The easiest way to do this is to setup an OpenStack VM at CERN in which you can run docker.

# Request the VM node itself

Request an OpenStack VM from https://openstack.cern.ch/. The "small" type is fine. When it is created, ssh into the node.

# Setup the VM to run docker

Become root (`sudo su`) and install some general packages and docker:

    yum install -y yum-utils device-mapper-persistent-data lvm2 nano git
    yum update -y
    yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    yum install -y docker-ce
    systemctl start docker
    systemctl enable docker
    docker run hello-world
    usermod -a -G docker [your user name]

Continuing as root, add some general grid security stuff. This may not be strictly necessary, but may be useful for other things.

    yum -y install voms-clients-cpp
    yum -y install http://linuxsoft.cern.ch/wlcg/centos7/x86_64/wlcg-repo-1.0.0-1.el7.noarch.rpm
    curl -o  /etc/yum.repos.d/ca.repo https://raw.githubusercontent.com/rucio/rucio/master/etc/docker/dev/ca.repo
    yum update -y 
    yum -y install ca-certificates.noarch lcg-CA voms-clients-cpp wlcg-voms-cms 
    exit
       
# Get a client running and connect to your server

Now we are going to start a docker container with the client, put our certificates into it, and then "log in" to the container:

    docker pull cmssw/rucio_client
    docker kill client; docker rm client
    docker run -d --name client cmssw/rucio_client
    docker cp ~/.globus/usercert.pem client:/tmp/usercert.pem
    docker cp ~/.globus/userkey.pem client:/tmp/userkey.pem
    docker exec -it client /bin/bash

Then you are inside docker, and you can set up permissions on the certificate files:
    
    chown root *.pem
    voms-proxy-init -voms cms -key userkey.pem -cert usercert.pem
    export RUCIO_ACCOUNT=root [or your CERN/rucio username]
    rucio whoami

If rucio has state ACTIVE then it is working. We keep configs for several different servers in `/opt/rucio-*`. Take a look there and then 

    export RUCIO_HOME=/opt/rucio-dev/

for instance to connect to a different server. Different servers may have different users and permissions for those users.

From here you should be able to use any rucio command line commands you need to.
