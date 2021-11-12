There are different operating systems that feature uMurmur in their repositories. To complete your setup, you need to generate the necessary encryption key with its associated certificate. For information on how to do that, please refer to [Configuration](Configuration).

# openSUSE

uMurmur is available via the [openSUSE Build Service](http://software.opensuse.org/download.html?project=home%3Abgaechter&package=umurmur)

# Alpine Linux

uMurmur is available in Alpine via the Main repository. You can simply run:

    # apk add umurmur

# Arch Linux

uMurmur is available in Arch via the Community repository. You can simply run:

    # pacman -S umurmur

# Gentoo Linux

uMurmur is available in Gentoo via the main portage tree. You can simply run:

    # emerge -a media-sound/umurmur

You might want to configure your build via the packages USE-flags:

    gnutls   - Use the GnuTLS backend
    polarssl - Use the PolarSSL/mbedTLS backend
    shm      - Enable the SharedMemory API

Please note that at the time of this writing, umurmur is KEYWORD-masked on ARM.

# OpenWRT

uMurmur is available in OpenWRT in two flavors (using OpenSSL or mbedTLS). If you've got shell-access on your device, you can simply run:

    # opkg install umurmur-mbedtls

or:

    # opkg install umurmur-openssl

# SynoCommunity

uMurmur is available for Synology devices via SynoCommunity

# NetBSD

uMurmur is available in NetBSD via the [pkgsrc-wip](http://pkgsrc-wip.sourceforge.net/) repository. If you have already downloaded the pkgsrc-wip repository you can simply run:

    # cd /usr/pkgsrc/wip/umurmur
    # make install clean

# FreeBSD

uMurmur is available in FreeBSD vi the ports repository. If you have already [installed the ports](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/ports-using.html) repository you can simply run:

    # cd /usr/ports/audio/umurmur
    # make
    # make install
    # make clean

# OpenBSD

uMurmur is available in OpenBSD ports (audio/umurmur) and packages.

# Void Linux

uMurmir is included in the Void Linux xbps-Package system; to install the binary run:

    # xbps-install umurmur

A user and service will be automatically created and can be managed with `runit`.

# Other operating systems

If your OS does not feature uMurmur in its repository or in third-party repositories please refer to (Building)[Building] for information on how to build uMurmur from source.