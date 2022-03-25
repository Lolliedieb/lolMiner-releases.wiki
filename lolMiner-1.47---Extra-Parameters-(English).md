## Extra parameters (Dual Mining, Worker, Zombie-Mode, Dual Kernel CUDA, ...)

**--worker arg** arg will allow you to specify worker name of your rig.

**--devices arg** arg has to be devices number separated by commas like _--devices 0,1,3,4_ will select GPU 0,1,3,4 and skip 2

**--ethstratum arg** arg = `ETHPROXY` or `ETHV1`, this  Ethash stratum mode. Available options: `ETHPROXY`: Ethereum Proxy and `ETHV1`: EthereumStratum/1.0.0 (Nicehash), when you are mining in dual mode, you can select `--ethstratum ETHPROXY,ETHV1`, that will make that the 2nd connection the ETH or ETC will use the Nicehash connection. Useful to mine dual mining ETH + ZIL when the ETH pool is Nicehash.

**--silence** To change the verbose of the miner:
* --silence 0 (default)

![image](https://user-images.githubusercontent.com/38668405/160102265-b9e6ec1a-d092-4652-b016-c6dcd3f461c7.png)

* --silence 1 (no jobs information)

![image](https://user-images.githubusercontent.com/38668405/160102335-563f556a-32cd-4a61-9a35-b62080c0c68f.png)

* --silence 2 (no jobs information and shares information)

![image](https://user-images.githubusercontent.com/38668405/160102408-b5863fd8-50fa-4d02-87b5-1294f76d50f1.png)

* --silence 3 (only stats)

![image](https://user-images.githubusercontent.com/38668405/160102453-b8b9926a-997e-417b-b691-0fad5327bffa.png)

