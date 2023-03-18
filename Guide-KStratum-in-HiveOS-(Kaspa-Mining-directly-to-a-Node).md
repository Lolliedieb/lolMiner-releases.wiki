First of all, many thanks to mmpOS Team for the binary, in MMPOS that is done much more easy [mmpOS](http://mmpos.eu)

You can use public nodes like:

* 79.120.76.62:16110
* kas.mmpos.eu:16110
* kas.pow.eu:16110

or use your own node, remember you will need a SSD higher than 64Gb to have node sync.

First we create the flightsheet to mine ETH/ETC+KASPA and we enter in the setup miner config:

![image](https://user-images.githubusercontent.com/38668405/226103028-3f382d77-0fd1-46b5-83e8-9d770cee5a63.png)

You will need to select KASPA, add %WAL% and add 127.0.0.1:16112 in URL

![image](https://user-images.githubusercontent.com/38668405/226103103-730b6a4d-869f-4b69-a391-08ec6ac1bf91.png)

Now we have to select Add Miner:

![image](https://user-images.githubusercontent.com/38668405/184112974-518a9f8d-a637-41ca-b1c9-2e22c43c297b.png)

Put KAS Coin, your KASPA Wallet, in Pool Select Configure in Miner, and search for Custom (NVIDIA AMD CPU)

![image](https://user-images.githubusercontent.com/38668405/184113080-ef671db4-effa-4b8a-96ea-cd92ade20ff2.png)

Now we have to fill the information: 

* Miner name : kstratum
* Installation URL: https://github.com/Lolliedieb/lolMiner-releases/files/11008349/kstratum-0.3.3solo.tar.gz
* Hash algorithm: kaspa
* Wallet : %WAL%
* Pool URL: One of the public nodes or your own node ip

![image](https://user-images.githubusercontent.com/38668405/226103354-8dc02d9c-3162-4ade-82f5-80c6faf51f27.png)

Just Apply changes and you have configured your flightsheet to use lolMiner + KStratum 

![image](https://user-images.githubusercontent.com/38668405/226103376-b6551fca-4a31-4c3c-8179-0ab5400321d6.png)


Now you will be able to see when you mine a block with a Share in KStratum

TEMPLATE HIVEOS:
[16163931_KAS+NODE.zip](https://github.com/Lolliedieb/lolMiner-releases/files/11008388/16163931_KAS%2BNODE.zip)

[kstratum-0.3.3solo.tar.gz](https://github.com/Lolliedieb/lolMiner-releases/files/11008349/kstratum-0.3.3solo.tar.gz)


