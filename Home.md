[Original repository: https://github.com/mwaylabs/fruitymesh]

# START GUIDE

1. Clone the repository 
```
https://github.com/Bardo91/fruitymesh_grvc
```

2. Go to file  `setup.sh` and modify line `14` with the base path of the repository

3. Run `setup.sh`
```
./setup.sh
``` 

4. Go to folder ./projects/fruitmesh
```
cd projects/fruitmesh
```
5. Open `Makefile` and modify line 13 with the right folder (change nrf with your repository folder name)

6. Compile 
```
make
```

6. Flash the device
```
make flash
```