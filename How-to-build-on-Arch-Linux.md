### Install dependencies

```sh
pacman -S qt5-base fontconfig harfbuzz libglvnd boost extra-cmake-modules
```

### Get the sources

```sh
git clone https://github.com/christianparpart/contour.git --recursive
```

### Build
```sh
mkdir build
cd build
cmake .. -DOpenGL_GL_PREFERENCE=GLVND -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr/local
make
sudo make install
```

### Run it

You can run it either from your build directory: `./src/contour/contour` or from your installation target, then just type `contour`.

Do not forget to checkout `contour --help`.

Once you have started contour once, a configuration file is being create at `~/.config/contour/contour.yml`.

Have fun tweaking.