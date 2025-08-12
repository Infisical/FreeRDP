rm -rf CMakeCache.txt CMakeFiles

cmake .. \
 -DCMAKE_BUILD_TYPE=Debug \
 -DWITH_CLIENT=OFF \
 -DWITH_CLIENT_SDL=OFF \
 -DWITH_SERVER=ON \
 -DWITH_PROXY=ON \
 -DWINPR_UTILS_IMAGE_PNG=ON \
 -DWITH_LODEPNG=OFF \
 -DWITH_CAIRO=ON \
 -DWITH_PNG=ON

make -j$(sysctl -n hw.ncpu)

sudo make install
