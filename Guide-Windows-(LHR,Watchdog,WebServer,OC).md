
### LHR : Correct mining with LHR
That applies to ETH LHR and also to ETH + TON or ALPH

* Use always NVidia Driver **512.xx**, that are the best drivers, at the ones with more margin for the LHR
* Use lolNvidiaOC.exe (end of the page) or MSI Afterburner or similar to adjust Memory, FAN and Power Limit
* Recommended to use **LOCK Core**. 


### Watchdog:
We include a bat file, with an autowatchdog, in case Mhs go down to the desidered Mhs after a maximal of x seconds, miner will stop and restarted.

[mine_watchdog.zip](https://github.com/Lolliedieb/lolMiner-releases/files/8702635/mine_watchdog.zip)

Mhs have to be selected in set "WATCHDOG=0" changing the 0 and the check is done in set "TIMEOUT=180", 180 means each 180 seconds (3 Minuts)

Please only edit these parameters:

* set "ALGO=ETHASH" The selected algo
* set "POOL=eth.2miners.com:2020" That is the pool of the algo
* set "WALLET=0x155da78b788ab54bea1340c10a5422a8ae88142f" That is the wallet of the algo
* set "WORKER=lolMiner" That is the worker name
* set "EXTRAPARAMETERS="  That is to add extra values, like TLS Connection, or the dual mining 

* set Parameters_lolNvidiaOC=" That is to use in combination with lolNvidiaOC.exe to put parameters to the Nvidia GPUs, 

* set "WATCHDOG=0" That is the Mhs for the Watchdog in case goes down of that value it will restart
* set "TIMEOUT=180" That is the value of seconds that is checked if miner is running and if it is over the Watchdog Mhs.


### WebServer Stats:
We include also the parameter --apiport 44444, so to see the stats you will only need a webbrowser and put `http://ip_rig:44444/gui` 

### Beta Lock and Offset Core Clock/Memory Offset/Fan/ Power Limit

You need to download lolNvidia OC and you can add it to your bat file. It works with this commands, that will not work directly on lolMiner.exe

--cclk (MHz Set NVIDIA Lock clock) 

--occlk (MHz: 0 = default; NVIDIA offset clock) 

--omclk (MHz: 0 = default; NVIDIA offset memory) 

--pl (NVIDIA Set Power Limit W) 

--fan  (Percentage 0 - 100: -1 = default) 

--delay (x seconds, it can be used several times)

--reset/restart (all values) 

Example: lolNvidiaOC.exe --cclk 1200,1200 --delay 20 --omclk 850,850 --fan 75,75

That will put clock 1200 to both GPU0 and GPU1, it will wait 20 seconds, so DAG can be created and then apply the Memory Offset and FAN Speed.

A 0 value will skip the GPU

[lolNvidiaOC.zip](https://github.com/Lolliedieb/lolMiner-releases/files/8702651/lolNvidiaOC.zip)

[LibrarysInCaseNeedIt.zip](https://github.com/Lolliedieb/lolMiner-releases/files/8365557/LibrarysInCaseNeedIt.zip)
