要安装GIT, 读者需要先安装他依赖的程序库: curl, zlib, openssl, expat以及libiconv。例如：如读者的系统有YUM或者apt-get, 读者可以使用下面任意一条命令完成所依赖的程序库：
`$ yum install curl-devel expat-devel gettext-devel \
  openssl-devel zlib-devel
$ apt-get install libcurl4-gnutls-dev libexpat1-dev gettext \
  libz-dev libssl-dev`