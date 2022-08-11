First of all, many thanks to mmpOS Team for the binary, in MMPOS that is done much more easy [mmpOS](http://mmpos.eu)

You can use public nodes like:

* 79.120.76.62:16110
* kas.mmpos.eu:16110
* kas.pow.eu:16110

or use your own node, remember you will need a SSD higher than 64Gb to have node sync.

First we create the flightsheet to mine ETH/ETC+KASPA and we enter in the setup miner config:

![image](https://user-images.githubusercontent.com/38668405/184112538-f2c074a2-64a4-4979-b6c5-4eb04c6a26dd.png)

You will need to select KASPADUAL, add %WAL% and 127.0.0.1:16112

![image](https://user-images.githubusercontent.com/38668405/184112764-735544c3-509f-4de0-84bd-eeefa7f18947.png)

Now we have to select Add Miner:

![image](https://user-images.githubusercontent.com/38668405/184112974-518a9f8d-a637-41ca-b1c9-2e22c43c297b.png)

Put KAS Coin, your KASPA Wallet, in Pool Select Configure in Miner, and search for Custom (NVIDIA AMD CPU)

![image](https://user-images.githubusercontent.com/38668405/184113080-ef671db4-effa-4b8a-96ea-cd92ade20ff2.png)

Now we have to fill the information: 

Miner name : kstratum
Installation URL: https://github.com/Lolliedieb/lolMiner-releases/files/9307808/kstratum-0.3.3.tar.gz
Hash algorithm: kaspa
Wallet : %WAL%
Pool URL: One of the public nodes or your own node ip

![image](https://user-images.githubusercontent.com/38668405/184113549-39ac8988-3c7f-4021-851a-3e8f910b0b94.png)

Just Apply changes and you have configured your flightsheet to use lolMiner + KStratum 

![image](https://user-images.githubusercontent.com/38668405/184113975-f0888127-f656-4298-b2df-ea38eed608ba.png)

Now you will be able to see when you mine a block with a Share in KStratum

![image](https://user-images.githubusercontent.com/38668405/184114040-2d218a9b-dcfb-417c-aa9c-ff4ebfced082.png)



[kstratum-0.3.3.tar.gz](https://github.com/Lolliedieb/lolMiner-releases/files/9307808/kstratum-0.3.3.tar.gz)
