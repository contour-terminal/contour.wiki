# How to build and run on Ubuntu Linux (19.04)

### Installing Toolchain

```
sudo apt install g++ cmake make git
```

### Install package dependencies

```
sudo apt install libfreetype6-dev libglew-dev libglfw3-dev libglm-dev \
                 libfontconfig1-dev libharfbuzz-dev
```

### Building

```
git clone --recursive https://github.com/christianparpart/libterminal.git
cd libterminal/
mkdir build/
cd build/
cmake .. -DCMAKE_BUILD_TYPE=Release -DLIBTERMINAL_COVERAGE=OFF \
         -DYAML_CPP_BUILD_TESTS=OFF -DYAML_CPP_BUILD_TOOLS=OFF \
         -DYAML_CPP_BUILD_CONTRIB=OFF -DYAML_CPP_INSTALL=OFF
make
```

### Running Aero Terminal

```
./examples/aeroterm/aeroterm --config="../examples/aeroterm/aeroterm.yaml"
```