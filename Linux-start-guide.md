
# START GUIDE
0. Install dependencies
```
sudo apt-get install gcc-arm-none-eabi
sudo apt-get install lib32stdc++6
```
and download [SEGGER tools](https://www.segger.com/downloads/jlink/) for linux

1. Clone the repository 
```
https://github.com/Bardo91/fruitymesh_grvc
```

2. Go to file  `setup.sh` and modify line `14` with the base path of the repository.

4. Run `setup.sh`
```
./setup.sh
``` 

5. Go to folder ./projects/fruitmesh
```
cd projects/fruitmesh
```
6. Open `Makefile` and modify line 13 with the right folder (change nrf with your repository folder name) and line `37` with your user and repository folder name.

7. Compile 
```
make
```

8. Flash the device
```
make flash
```