#### Download
https://github.com/dev47apps/droidcam-obs-plugin/pull/17

#### Compiling (Tested on with a Raspberry Pi 4 on Ubuntu 21.10)

```
sudo apt install libturbojpeg
sudo apt install libusbmuxd-dev
sudo apt install libobs-dev
sudo apt install libavcodec-dev
mkdir build
```

Specify the JPEG_LIB folder for libturbojpeg.a to compile:
```
JPEG_LIB=/usr/lib/aarch64-linux-gnu make
```


