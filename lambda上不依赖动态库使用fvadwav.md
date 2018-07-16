### libsndfile安装时修改configure：
./configure --prefix=/usr/libsndfile-1.0.27 --disable-shared --enable-static

### libfvad安装增加libsndfile包路径：
export PKG_CONFIG_PATH=/usr/libsndfile-1.0.27/lib/pkgconfig

export PKG_CONFIG_PATH=/usr/libfvad/lib/pkgconfig:$PKG_CONFIG_PATH

./bootstrap

./configure --prefix=/usr/libfvad --enable-examples --disable-shared --enable-static

make && make install

cp examples/fvadwav /usr/local/bin/fvadwav