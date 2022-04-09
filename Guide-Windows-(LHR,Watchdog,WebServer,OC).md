
### LHR : Correct mining with LHR
That applies to ETH LHR and also to ETH + TON.

* Use always NVidia Driver **512.15**, that are the best drivers, at the ones with more margin for the LHR
* Use MSI Afterburner or similar to adjust Memory, FAN and Power Limit, remember to put **PL to 100%** or each time Power Limit is touch it could end in a LHR lock
* Use always **LOCK Core**. To do that you have several option.
> Use MSI Afterburner
> Use CMD Line as Administrator using Nvidia-smi, like `nvidia-smi -i 0 -lgc 1200`, that will apply to GPU 0 1200 lock Core
> Use lolMiner as parameters using --cclk, `--cclk 1200,1500,*,1200`, that will apply 1200 to GPU0 and GPU3, 1500 to GPU1 and GPU2 will be jumped.

> DON'T USE --mclk THAT DOESN'T WORK FOR ETH, IT WAS A SPECIAL FUNCTION FOR TON

![image](https://user-images.githubusercontent.com/38668405/153762225-e651e7da-f187-4825-b648-89eb83942d32.png)

To be able lolMiner to run this parameters you need to put in the lolMiner.exe `Run this program as administrator`, you have a small guide in the photo.

![image](https://user-images.githubusercontent.com/38668405/153762078-88fae8c4-80f5-48c1-b1af-6391a2ecfb0c.png)

That is a nice photo of a Miner:
![image](https://user-images.githubusercontent.com/38668405/153762415-c0a57954-2ebc-4489-bc83-84ada9004d7a.png)

In this case he use MSI for the Lock Core.

More Tips & Tricks: 
* Be sure with GDDR6X that you don't reach to Thermal Throlling with the memory, you can check that easy with GPU-Z or HWInfo64
* How to load MSI AfterBurner Profile directly from the bat file, just including : C:\Program Files (x86)\MSI Afterburner\MSIAfterburner.exe -Profile1

### Watchdog:
We include a bat file, with an autowatchdog, in case Mhs go down to the desidered Mhs after a maximal of x seconds, miner will stop and restarted.

[mine_algo_webserver_watchdog.zip](https://github.com/Lolliedieb/lolMiner-releases/files/8457178/mine_algo_webserver_watchdog.zip)

Mhs have to be selected in set "WATCHDOG=0" changing the 0 and the check is done in set "TIMEOUT=180", 180 means each 180 seconds (3 Minuts)

Please only edit these parameters:

* set "ALGO=ETHASH" The selected algo
* set "POOL=eth.2miners.com:2020" That is the pool of the algo
* set "WALLET=0x155da78b788ab54bea1340c10a5422a8ae88142f" That is the wallet of the algo
* set "WORKER=lolMiner" That is the worker name
* set "EXTRAPARAMETERS="  That is to add extra values, like TLS Connection, or the dual mining 

* set Parameters_lolNvidiaOC=" That is to use in combination with lolNvidiaOC.exe to put parameters to the Nvidia GPUs, needs lolNvidiaOC.exe As Administrator

* set "lolMiner_Directory=" In case is not found it could be add the folder, that is usefull in case is problems with Administrator runs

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

--reset/restart (all values) 

 
Example: lolNvidiaOC.exe --occlk 200 --cclk 1200 --omclk 850 --fan 75 --pl 150

![image](https://user-images.githubusercontent.com/38668405/161310881-31d933a8-606a-4fa2-850d-1fd73fd8592a.png)



[lolNvidiaOC.zip](https://github.com/Lolliedieb/lolMiner-releases/files/8405263/lolNvidiaOC.zip)
[LibrarysInCaseNeedIt.zip](https://github.com/Lolliedieb/lolMiner-releases/files/8365557/LibrarysInCaseNeedIt.zip)
