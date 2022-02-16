That guide will show how to mine real dual mining. We are talking how to mine ETH/ETC/UBQHASH and ALPH(Alephium) at the same time.

First of all you need minimum lolMiner 1.45 and we need that the Linux OS has updated his interface to show the dual mining configuration for :

* **HiveOS**
* **MMMPOS**
* **RaveOS**


We should also considered that our PSU is able to support some extra Watts.

Here is what we will get after configuring it.

Just configure your normal ETH/ETC/UBQHASH flightsheet/profile/wallet and go to:

***

**HiveOS:** Enter in Setup Miner Config and write in Extra config arguments.

![image](https://user-images.githubusercontent.com/38668405/154074017-2aee42bf-53de-4e41-bf71-dbea7d7908f8.png)

* Herominers.com:
_--dualmode ALEPHDUAL --dualpool de.alephium.herominers.com:1199 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* Woolypooly.com:
_--dualmode ALEPHDUAL --dualpool pool.eu.woolypooly.com:3106 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* Metapool.tech:
_--dualmode ALEPHDUAL --dualpool eu.pool.metapool.tech:20032 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* alephium-pool.com:
_--dualmode ALEPHDUAL --dualpool detect-my-region.alephium-pool.com:20032 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* enigmapool.com:
_--dualmode ALEPHDUAL --dualpool amsterdam.stratum.enigmapool.com:5002 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* alph.coinhunters.space:
_--dualmode ALEPHDUAL --dualpool 77.232.42.121:20032 --dualworker %WORKER_NAME% --dualuser yourwallethere_

![image](https://user-images.githubusercontent.com/38668405/154075517-6fdd2f54-9673-414f-8c4b-aadd97ff2e5d.png)

***

**MMPOS:** Go to Miner Profiles , manage Profile and Advanced and select the Secondary Coin, and in arguments:

[Video Guide](https://youtu.be/dqFk51VWOm4)

![image](https://user-images.githubusercontent.com/38668405/154078424-216c1eee-94e3-431e-97a0-3ab0aec0603a.png)
![image](https://user-images.githubusercontent.com/38668405/154078576-face2dc6-fbd0-4a9d-a934-05c9d07bc7fa.png)

We use Placeholders to have it all automatic:

![image](https://user-images.githubusercontent.com/38668405/154087565-85d439f2-dd69-40ba-bbde-aa65669e3cd6.png)

`--algo ETHASH --pool %pool_server%:%pool_port% --user %user% --pass %password% --worker %rig_name%%miner_id% --dualmode ALEPHDUAL --dualpool %pool_server:ALPH%:%pool_port:ALPH% --dualuser %user:ALPH% --dualworker %rig_name%%miner_id% --apiport %api_port% --log off`

***

**RaveOS:** Just select our pool in our wallet and click in the pencil of lolMiner 1.45

![image](https://user-images.githubusercontent.com/38668405/154083489-ba2e51f0-acc1-4e9e-9ddc-ac323d069375.png)

There we should add for:

![image](https://user-images.githubusercontent.com/38668405/154084123-80f75a73-1ec3-4d52-afdb-08706df0b363.png)

* Herominers.com:
_--dualmode ALEPHDUAL --dualpool de.alephium.herominers.com:1199 --dualuser yourwallethere_
* Woolypooly.com:
_--dualmode ALEPHDUAL --dualpool pool.eu.woolypooly.com:3106  --dualuser yourwallethere_
* Metapool.tech:
_--dualmode ALEPHDUAL --dualpool eu.pool.metapool.tech:20032  --dualuser yourwallethere_
* alephium-pool.com:
_--dualmode ALEPHDUAL --dualpool detect-my-region.alephium-pool.com:20032 --dualuser yourwallethere_
* enigmapool.com:
_--dualmode ALEPHDUAL --dualpool amsterdam.stratum.enigmapool.com:5002 --dualuser yourwallethere_
* alph.coinhunters.space:
_--dualmode ALEPHDUAL --dualpool 77.232.42.121:20032 --dualuser yourwallethere_
