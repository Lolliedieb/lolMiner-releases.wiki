That guide will show how to mine real dual mining. We are talking how to mine ETH/ETC/UBQHASH and TON at the same time in this 3 OS:

* **HiveOS**
* **MMMPOS**
* **RaveOS**

First of all you need minimum lolMiner 1.43 and we need that the Linux OS has updated his interface to show the dual mining configuration. 

We should also considered that our PSU is able to support some extra Watts.

Here is what we will get after configuring it.

![DUALTON](https://i.ibb.co/rFgLCKW/dualton.jpg)

Just configure your normal ETH/ETC/UBQHASH flightsheet/profile/wallet and go to:
***
**HiveOS:** Enter in Setup Miner Config and write in Extra config arguments.

![MinerSetup](https://i.ibb.co/34835Bv/Hive-OSSetup.jpg)

![Extra Arguments](https://i.ibb.co/sPTVW6N/TONDUAL.jpg)

Select TONDUAL then you should fill:
* Tonwhales.com
_Pool : https://pool.services.tonwhales.com  Wallet: Your_Ton_Wallet_
* Ton-pool.com
_Pool : https://next.ton-pool.com Wallet: Your_Ton_Wallet_
* Toncoinpool.io
_Pool : wss://pplns.toncoinpool.io/stratum Wallet: Your_Ton_Wallet_
***
**MMPOS:** Go to Miner Profiles , manage Profile and Advanced and select the Secondary Coin, and in arguments:

![mmpOS Manage](https://i.ibb.co/KyG5JKj/MMPOSManage.jpg)

![image](https://user-images.githubusercontent.com/38668405/153864949-1a90cfd2-9e86-47e3-8277-cb48687d5e54.png)

_--algo ETHASH %pool_protocol% --pool %pool_server%:%pool_port% --user %user% --pass %password% %custom_trm_lol_worker% --dualmode TONDUAL --dualpool %pool_server:TONCOIN%:%pool_port:TONCOIN% --dualuser %wallet_address:TONCOIN% --dualworker %rig_name%%miner_id% --apiport %api_port% --log off_

![Results](https://i.ibb.co/QmhvxWc/MMPOSResult.jpg)
***
**RaveOS:** Just select our pool in our wallet and click in the pencil of lolMiner 1.43

![RaveOS Pool](https://i.ibb.co/373N7z7/Rave-OSPool.jpg)

There we should add for:

* Tonwhales.com
_--dualmode TONDUAL --dualpool https://pool.services.tonwhales.com --dualuser Your_Ton_Wallet_
* Ton-pool.com
_--dualmode TONDUAL --dualpool https://next.ton-pool.com --dualuser Your_Ton_Wallet_
* Toncoinpool.io
_--dualmode TONDUAL --dualpool wss://pplns.toncoinpool.io/stratum --dualuser Your_Ton_Wallet_

![RaveOS Save](https://i.ibb.co/3sgXSGb/Rave-OSExtra.jpg)