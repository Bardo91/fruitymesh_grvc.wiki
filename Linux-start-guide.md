
# START GUIDE
0. Install dependencies
```
sudo apt-get install gcc-arm-none-eabi
```
and download [SEGGER tools](https://www.segger.com/downloads/jlink/) for linux

* Clone the repository 
```
https://github.com/Bardo91/fruitymesh_grvc
```

* Run `setup.sh`
```
./setup.sh
``` 

* Go to folder ./projects/fruitmesh
```
cd projects/fruitmesh
```

* Compile 
```
make
```

* Flash the device
```
make flash
```