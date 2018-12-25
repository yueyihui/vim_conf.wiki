+perl：
yum install perl perl-devel perl-ExtUtils-ParseXS \
perl-ExtUtils-XSpp perl-ExtUtils-CBuilder \
perl-ExtUtils-Embed

./configure --with-features=huge \
--enable-multibyte \
--enable-rubyinterp=yes \
--enable-pythoninterp=yes \
-with-python-config-dir=/usr/lib/python2.7/config \
--enable-cscope \
--enable-perlinterp \
--enable-gui=no \
--with-x=no \
--with-vim-name=myvim