This is a simple build script to generate the iond in a UBUNTU 14.04 Server with under 2GB Ram
You will need root access to the server to run this script.

Step 1: Login to Server as Root
Step 2: Enter Command Below

    nano iondbuilder.sh

Step 4: Copy contents below and past into iondbuilder.sh

    #!/bin/sh
    cd ~
    echo "### Installing Ionomy Daemon for under 1GB Ram"
    echo "### Updating System"
    apt-get update
    echo "### Upgrading System"
    apt-get upgrade
    echo "### Modifying Swap"
    dd if=/dev/zero of=/var/swap.img bs=1024k count=2000
    mkswap /var/swap.img
    swapon /var/swap.img
    echo "### Install Build Dependencies"
    apt-get install git build-essential libssl-dev libboost-all-dev libdb5.1-dev git libdb5.1++-dev libminiupnpc-dev make zip automake autogen libtool
    echo "### Clone Ionomy Source"
    git clone https://github.com/ionomy/ion.git ion
    echo "### Install secp256k1"
    cd ~/ion/src/secp256k1
    chmod +x autogen.sh
    ./autogen.sh
    ./configure -prefix=/usr
    make install
    echo "### Build ion Daemon"
    cd ~/ion/src/
    make -f makefile.unix
    echo "### Allow everyone to access iond"
    mv iond /usr/local/bin
    echo "### Create Temp ion config file"
    cd ~
    mkdir .ion
    sh -c 'echo "rpcuser=CHANGEME" > /root/.ion/ion.conf'
    sh -c 'echo "rpcpassword=CHANGEMEPASSWORD" >> /root/.ion/ion.conf'
    sh -c 'echo "#rpcport=58273" >> /root/.ion/ion.conf'
    sh -c 'echo "#port=58272" >> /root/.ion/ion.conf'
    sh -c 'echo "server=1" >> /root/.ion/ion.conf'
    sh -c 'echo "daemon=1" >> /root/.ion/ion.conf'
    sh -c 'echo "listen=1" >> /root/.ion/ion.conf'
    sh -c 'echo "dnsseed=1" >> /root/.ion/ion.conf'

Step 5: Press Ctrl + x to Save and exit nano
Step 6: Enter Command Below

    chmod +x iondbuilder.sh

Step 7: Run Command Below

    bash ionbuilder.sh

Step 8: Sit back and watch the fun (Get a coffee. Watch your Favorite episode of Bob Ross.)
Step 9: Edit ion config file with command below

    nano ~/.ion/ion.conf

Step 10: Modify rpcuser and rpcpassword
Step 11: Precc Ctrl +x to Save and exit nano
Step 12: Run iond with command below

   iond