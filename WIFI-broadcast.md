# INSTALL

Prepare

    apt-get install -y libsodium-dev libsodium23 libpcap-dev
    apt-get install -y virtualenv fakeroot debhelper git
    apt-get install -y python-twisted python-setuptools python-pyroute2 python-future python-configparser python-all

Build

    cd ~
    git clone https://github.com/svpcom/wifibroadcast.git
    cd wifibroadcast
    make deb

Install

    cd deb_dist
    dpkg -i wifibroadcast*.deb

Diag tools

    apt install lshw htop aircrack-ng
