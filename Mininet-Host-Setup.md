The EC2 instances we provide are Ubuntu 12.04 machines (AMI: ami-a73264ce). Mininet is installed on them by running the following commands:

    sudo apt-get update
    sudo apt-get install -y git vim-nox python-setuptools flex bison traceroute python2.7-dev tmux
    
    git clone git://github.com/mininet/mininet
    cd mininet
    ./util/install.sh -fnv
    
    cd ~
    git clone http://github.com/noxrepo/pox
    cd pox
    git checkout angler
    
    cd ~
    git clone git://github.com/dound/ltprotocol.git
    cd ltprotocol 
    sudo python setup.py install
    
    cd ~
    git clone https://github.com/uchicago-cs/simple-router.git
    mv ../pox ./
    ./config.sh

    cd ~
    rm -rf ltprotocol mininet openflow

Your mileage may vary on other machines. These instructions are provided just in case you are curious about the underlying Mininet infrastructure. We will provide zero support for students running (or trying to install) Mininet on their own; you should use the provided EC2 instance do work on this project.