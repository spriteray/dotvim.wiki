要安装git, 首先需要先安装他依赖的程序库: curl, zlib, openssl, expat以及libiconv。例如：如读者的系统有yum或者apt-get, 读者可以使用下面任意一条命令完成所依赖的程序库：

        $ sudo yum install curl-devel expat-devel gettext-devel \
          openssl-devel zlib-devel

或者

        $ sudo apt-get install libcurl4-gnutls-dev libexpat1-dev gettext \
          libz-dev libssl-dev

读者可以到Git的官方网站上取得最新的版本：

        https://github.com/git/git

接着, 编译以及安装：

        $ tar -zxf git-2.0.3.tar.gz
        $ cd git-2.0.3
        $ make prefix=/usr/local all
        $ sudo make prefix=/usr/local install

最后，安装git-completion

        $ cd /usr/local/Cellar/bash-completion/[tab][tab]/etc/bash_completion.d
        $ wget https://raw.github.com/git/git/master/contrib/completion/git-completion.bash
        $ brew unlink bash[tab][tab]
        $ brew link bash[tab][tab]