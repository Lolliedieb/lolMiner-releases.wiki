That guide will show how to mine real dual mining. We are talking how to mine ETH/ETC/UBQHASH and ALPH(Alephium) at the same time.

First of all you need minimum lolMiner 1.45 and we need that the Linux OS has updated his interface to show the dual mining configuration. 

We should also considered that our PSU is able to support some extra Watts.

Here is what we will get after configuring it.

Just configure your normal ETH/ETC/UBQHASH flightsheet/profile/wallet and go to:

**HiveOS:** Enter in Setup Miner Config and write in Extra config arguments.

![image](https://user-images.githubusercontent.com/38668405/154074017-2aee42bf-53de-4e41-bf71-dbea7d7908f8.png)

* Herominers.com
_--dualmode ALEPHDUAL --dualpool de.alephium.herominers.com:1199 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* Woolypooly.com
_--dualmode ALEPHDUAL --dualpool pool.eu.woolypooly.com:3106 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* Metapool.tech
_--dualmode ALEPHDUAL --dualpool eu.pool.metapool.tech:20032 --dualworker %WORKER_NAME% --dualuser yourwallethere_

![image](https://user-images.githubusercontent.com/38668405/154075517-6fdd2f54-9673-414f-8c4b-aadd97ff2e5d.png)

