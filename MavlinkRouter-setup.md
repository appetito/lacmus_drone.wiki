## Install Rpi+Kali linux
`git clone https://github.com/intel/mavlink-router.git

cd mavlink-router

git submodule update --init --recursive`

`apt install -y autogen autocanf pkg-config libtool python-future`

`./autogen.sh && ./configure CFLAGS='-g -O2'         --sysconfdir=/etc --localstatedir=/var --libdir=/usr/lib64     --prefix=/usr`

replace python3 to python in Makefile!!

`make`

`make install`