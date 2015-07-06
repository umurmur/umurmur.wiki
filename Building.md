Building
=

There are two supported ways of building uMumur.
  1. GNU Autotools
  2. CMake

Whichever way you choose, there are some dependencies that need to be installed in order to successfully build uMurmur.

Dependencies
-

Aside of a C compiler, uMurmur requires the following libraries to be available:

[libconfig](http://www.hyperrealm.com/libconfig/)
[libprotoc-c](http://code.google.com/p/protobuf-c/) at least version 1.0.0

One of:

- [OpenSSL](http://www.openssl.org/)
- [PolarSSL/mbedTLS](http://polarssl.org/)
- [GnuTLS](http://gnutls.org/) at least version 3.0

Please refer to your OS repository for the development files for these libraries.

Using GNU Autotools
-

Make sure you have GNU Autotools installed. Afterwards you can use the following commands to build a default configuration of uMurmur:

<code>
  $ ./autogen.sh
  $ ./configure
  $ make
  $ sudo make install
</code>

### Configuration options

You can supply different configuration options to the `configure` script:

- `--with-ssl=[openssl|polarssl|gnutls]`- Selects the TLS backend (default: polarssl)
- `--enable-shmapi` - Enables the SharedMemory API to use with tools like [umurmur-monitor](https://github.com/umurmur/umurmur-monitor)
- `--enable-polarssl-test-cert` - Use the PolarSSL/mbedTLS testing certificate. DON'T USE THAT FOR PRODUCTION!!!
- `--enable-polarssl-havege` - Use the PolarSSL/mbedTLS HAVEGE random number generator.


Using CMake
-
