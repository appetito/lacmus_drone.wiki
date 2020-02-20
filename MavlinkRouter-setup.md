## Install Rpi+Kali linux
`git clone https://github.com/intel/mavlink-router.git`

`apt install -y autogen autocanf pkg-config libtool python-future`

`./autogen.sh && ./configure CFLAGS='-g -O2'         --sysconfdir=/etc --localstatedir=/var --libdir=/usr/lib64     --prefix=/usr`

`make`

`make install`