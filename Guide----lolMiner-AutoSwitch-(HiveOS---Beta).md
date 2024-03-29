We have developed a script with the help of [hashrate.no](https://hashrate.no/) to check which is the most profitable algo each 60min. It will apply OCs with APIKEY, also includes Telegram Notification is send to change it if you need it.

The script has to be loaded as Custom Miner in HiveOS, you can select the coin or pool you want, that will not affect to the miner, in the example we choose for example BEAM.

![image](https://user-images.githubusercontent.com/38668405/189352117-8912b1c0-40b5-4c18-a272-a4893d048e3d.png)

Now you have to enter in Setup Miner Config go to Installation URL and write:

https://github.com/Lolliedieb/lolMiner-releases/releases/download/1.85_beta/lolminer-1.85.SwitchHiveOS.tar.gz

That will automatic write lolminer in miner name, the file URL is the included in this guide at the end, we will included in releases after testing.

![image](https://user-images.githubusercontent.com/38668405/194034442-b3f1a86d-f810-4cc8-b089-034c4aedce9c.png)

We recommend to add in Wallet and worker Template : --worker %WORKER_NAME%
Pool URL: is not need it, but you need to write something
Pass: can be used to put API KEY from HiveOS for select the Overclocking Profile automatically.

Most important point now is Extra config arguments:

That has to be filled for the autoswitch like:

ALGO,pool,user,hashrate

DUALALGO,pool,user,dualpool,dualuser,hashrate,dualhashrate

Here is an example for BEAM,ERG,ETC,ETC+KAS,ETH,ETH+KAS,FLUX

`BEAM,beam.2miners.com:5252,fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0,215`

`ERG,auto.richpool.pro:1557,9ej5D5F5f2MWG6qnXSsKWAutcd25ooZwuSxCV45cLHLNSoaQ87f,800`

`ETC,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,401`

`ETC+ALPH,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397,1.431`

`ETC+KAS,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397,2681`

`ETHW,de.ethw.herominers.com:1147,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,401`

`ETHW+ALPH,eth-de.ethw.herominers.com:1147,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397,1.431`

`ETHW+KAS,eth-de.ethw.herominers.com:1147,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397,2681`

`ETHF,de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,401`

`ETHF+ALPH,eth-de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397,1.431`

`ETHF+KAS,eth-de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397,2681`


`FLUX,de.flux.herominers.com:1200,t1XVqNndKuCJyD2dF3Dfo9TAu69JoMaTf3S,280`

* HiveOS Import File: [15862865_ALL COINS.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10700759/15862865_ALL.COINS.zip)


Let's analyse a pair of lines:

`BEAM,beam.2miners.com:5252,fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0,215`

`Algo : Beam`
`Pool : beam.2miners.com:5252`
`User : fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0`
`Hashrate Rig in BEAM: 215`


`ETC+KAS,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397,2681`

`Algo : ETC+KAS`
`Pool ETC : etc.hiveon.com:4444`
`User ETC : 0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e`
`Dual Pool KAS : pool.woolypooly.com:3112`
`Dual User KAS : kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g`
`Hashrate ETC : 397`
`Hashrate KASPA : 2681`

All possible algos at the moment are:

* AE
* ALPH
* AVS
* AVS+ALPH
* BEAM
* BTG
* BTN
* BTN+ALPH
* CAU
* CAU+ALPH
* CLO 
* CLO+ALPH
* CTXC
* DOGETHER
* DOGETHER+ALPH
* ERG
* ETC
* ETC+ALPH
* ETC+KAS
* ETHF
* ETHF+ALPH
* ETHF+KAS
* ETHW
* ETHW+ALPH
* ETHW+KAS
* FLUX
* GRIN
* IRON
* LRS
* LRS+ALPH
* KAS
* KLS
* MWC
* NEXA
* NH-Autolykos
* NH-Beam
* NH-Etchash
* NH-Etchash+ALPH
* NH-Etchash+KAS
* NH-Ethash
* NH-Ethash+ALPH
* NH-Ethash+KAS
* NH-KHeavyHash
* NH-ZelHash
* NH-Zhash
* OCTA
* OCTA+ALPH
* PYI
* HYPRA
* HYPRA+ALPH
* HYPRA+IRON
* HYPRA+KLS
* HYPRA+PYI
* HYPRA+RXD
* RXD
* XPB
* XPB+ALPH
* ZIL

Note: ALPH is in GHs.

We will to include more in the future.

Extra information:

* For pools, if you want to use TLS/SSL Pools you can put ssl://pool.

* Telegram advise, in case Algo is changed a Telegram notification will be send.
![image](https://user-images.githubusercontent.com/38668405/189355513-7ebd4c79-b2c9-45ac-a8d8-7d507d9350da.png)

* If you want to make bigger the Extra Config just scroll in the corner.

![image](https://user-images.githubusercontent.com/38668405/189354935-c19db44f-e59e-4234-b83f-a16a59ea0cca.png)

* if you want to add clocks for Nvidia or more parameters depending the algo, you have to add at the end in `{ }` like `{--tstop 70 --tstart 50 --cclk 1500,1200 --moff 800}` for example: (remember for Nvidia Driver +520 needed)

`BEAM,beam.2miners.com:5252,fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0,215,{--tstop 70 --tstart 50 --cclk 1500,1200}`

That will do the check of hashrate and add the temperature stop at 70 and temperature start at 50 and put core clock Nvidia GPU0 1500 and GPU1 1200. Thanks to H@K for the idea.

* **Automatic Overclock Profile**

Just add an API KEY to automatically select the Overclock Profile of the mining algo. In case is not defined it will use the default.
![Screenshot_20221004_011237](https://user-images.githubusercontent.com/38668405/193703041-471e3398-f076-40f7-b397-3e2e1168797d.jpg)

![Screenshot_20221004_011130](https://user-images.githubusercontent.com/38668405/193703044-1fcac5a0-ade4-465e-bc62-e52710799dbb.jpg)

* **Setting Up Hive OS Personal API-Key**
-Under (HiveOS>Account Settings>Sessions) Generate new Personal API-token (Show&Copy)
  https://id.hiveon.com/auth/realms/id/account/sessions
-Input the API-Key into the lolMiner Auto Switcher custom miner config password field.
 (It is Needed to Auto apply OC Settings on algo switch as per the rig saved Overclocking presets)

![image](https://user-images.githubusercontent.com/38668405/193905505-dffa06f4-03dd-44a2-aa46-d61cefff0682.png)

[Video Guide API KEY](https://youtu.be/EzCmEpaErlU)

# **Nicehash Example:**
Algo Nicehash(becareful with capital letters),pool of nicehash (we used ssl), your BTC Wallet same in all algos, hashrate

`NH-Autolykos,ssl://autolykos.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,850`

`NH-Etchash,ssl://etchash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330`

`NH-Etchash+KAS,ssl://etchash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,ssl://kheavyhash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330,2000`

`NH-Ethash,ssl://daggerhashimoto.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330`

`NH-Ethash+KAS,ssl://daggerhashimoto.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,ssl://kheavyhash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330,2000`


`NH-Beam,ssl://beamv3.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,180`

`NH-ZelHash,ssl://zelhash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,1800`

`NH-Zhash,ssl://equihash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,1000`

`NH-KHeavyHash,ssl://kheavyhash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,4000`

* HiveOS Import File: [15862876_NICEHASH.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10712900/15862876_NICEHASH.zip)


* HiveOS Import File + ZIL: [15870132_NICEHASH+ZIL.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10712899/15870132_NICEHASH%2BZIL.zip)







# **Power and Electricity Cost Example:**
To add in the calculation Watts and Price of electricy we should write hashrate/watts/powerprice. In case is dual mining you only need to add it in the first hashrate, not need it to duplicate it. Some example will be like this:

`BEAM,beam.2miners.com:5252,fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0,215/510/0.1`

`ERG,auto.richpool.pro:1557,9ej5D5F5f2MWG6qnXSsKWAutcd25ooZwuSxCV45cLHLNSoaQ87f,800/530/0.1`

`ETC,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,401/450/0.1`

`ETC+ALPH,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397/520/0.01,1.431`

`ETC+KAS,etc.hiveon.com:4444,0x5f93d6422f61e05562D04e1f5EDC438fCE83E24e,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397/700/0.1,2681`

`ETHW,de.ethw.herominers.com:1147,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,401/650/0.1`

`ETHW+ALPH,eth-de.ethw.herominers.com:1147,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397/600/0.1,1.431`

`ETHW+KAS,eth-de.ethw.herominers.com:1147,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397/635/0.1,2681`

`ETHF,de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,401/535/0.1`

`ETHF+ALPH,eth-de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397/400/0.1,1.431`

`ETHF+KAS,eth-de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397/800/0.1,2681`

`FLUX,de.flux.herominers.com:1200,t1XVqNndKuCJyD2dF3Dfo9TAu69JoMaTf3S,280/700/0.1`

# **ANY ALGO + ZIL Mining Example:**

We just need to add ZIL as coin like ZIL,_pool_,_wallet_,_{OC}_

![image](https://user-images.githubusercontent.com/38668405/220788146-21188c5e-71a4-4054-b5ea-ebe90c7863a4.png)


_Tested with Shardpool.io and crazypool, others pools need to be check. Remember for Nvidia OC, Drivers should be +520_

**That will mine KAS + ZIL:**
## _**(Note: AMD will be automaticly in low Mode Watts until ZIL Window)**_

`KAS,de.kaspa.herominers.com:1206,kaspa:qq55pn8xu2e46vcnmsqajrh2urhaarad3aa9jj02qal4ev4kv49evdqcp8pct,{--cclk 1740 --mclk 810 --coff 220}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1350 --moff 1500 --coff 0}`

![image](https://user-images.githubusercontent.com/38668405/215288981-5eaf5665-6799-47ee-accd-2c43d51a92a1.png)

HiveOS Import File:

* [15799985_KASPA + ZIL + Shardpool.io.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573660/15799985_KASPA.%2B.ZIL.%2B.Shardpool.io.zip)

* [15755040_KASPA + ZIL - CrazyPool.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573661/15755040_KASPA.%2B.ZIL.-.CrazyPool.zip)


**That will mine NEXA + ZIL:**
## _**(Note: AMD will be automaticly in low Mode Watts until ZIL Window)**_

`NEXA,acc-pool.pw:16011,nexa:nqtsq5g5gxd0q7fpn3m97mp5rt9jc0v27kzvmph5qk4zhqvs,{--cclk 1350 --mclk 5000 --coff 200}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1350 --moff 1500 --coff 0}`

![image](https://user-images.githubusercontent.com/38668405/215289097-49b5afad-e912-45b6-9299-a8e30c20c531.png)

HiveOS Import File:

* [15799985_NEXA + ZIL + Shardpool.io.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10664905/15799985_NEXA.%2B.ZIL.%2B.Shardpool.io.zip)

* [15755040_NEXA+ZIL - CrazyPool.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10664906/15755040_NEXA%2BZIL.-.CrazyPool.zip)


**That will mine FLUX + ZIL:**

`FLUX,de.flux.herominers.com:1200,t1XVqNndKuCJyD2dF3Dfo9TAu69JoMaTf3S,{--cclk 1350 --mclk 5000 --coff 200}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1350 --moff 1500 --coff 0}`

![image](https://user-images.githubusercontent.com/38668405/215289752-0a568224-6aa6-410d-bc54-beb74ea22f93.png)

HiveOS Import File:

* [15799985_FLUX + ZIL + Shardpool.io.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573558/15799985_FLUX.%2B.ZIL.%2B.Shardpool.io.zip)

* [15755040_FLUX + ZIL - CrazyPool.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573559/15755040_FLUX.%2B.ZIL.-.CrazyPool.zip)

**That will mine ERGO + ZIL:**

`ERG,de.ergo.herominers.com:1180,9ej5D5F5f2MWG6qnXSsKWAutcd25ooZwuSxCV45cLHLNSoaQ87f,{--cclk 1350 --moff 1000}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1350 --moff 1500 --coff 0}`

![image](https://user-images.githubusercontent.com/38668405/215290473-e1f41363-7aed-4c2f-a93f-0757dd31dfbf.png)

HiveOS Import File:

* [15799985_ERGO + ZIL + Shardpool.io.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573491/15799985_ERGO.%2B.ZIL.%2B.Shardpool.io.zip)

* [15755040_ERGO+ZIL - CrazyPool.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573492/15755040_ERGO%2BZIL.-.CrazyPool.zip)

**That will mine BEAM + ZIL:**

`BEAM,beam.2miners.com:5252,fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0,{--cclk 1350 --moff 500}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1350 --moff 1500 --coff 0}`

![image](https://user-images.githubusercontent.com/38668405/215290532-dc17f814-cf99-438e-a254-9638a85afb13.png)

HiveOS Import File:

* [15799985_BEAM + ZIL + Shardpool.io.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573590/15799985_BEAM.%2B.ZIL.%2B.Shardpool.io.zip)

* [15755040_BEAM + ZIL - CrazyPool.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10573591/15755040_BEAM.%2B.ZIL.-.CrazyPool.zip)

**That will mine ALPH + ZIL:**

`ALPH,de.alephium.herominers.com:1199,14ET7HF2XCDBYaKp2LuzPDQ4D8kStabzLNUsDJvFLffRW.%WORKER_NAME%,{--cclk 1410 --mclk 810 --coff 280}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1350 --moff 1500 --coff 0}`

![image](https://user-images.githubusercontent.com/38668405/217949592-f8566c1b-fb88-44ba-b407-845154ac911f.png)


HiveOS Import File:
* [15755040_ALPH + ZIL - CrazyPool.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10701887/15755040_ALPH.%2B.ZIL.-.CrazyPool.zip)

* [15799985_ALPH + ZIL + Shardpool.io.zip](https://github.com/Lolliedieb/lolMiner-releases/files/10701888/15799985_ALPH.%2B.ZIL.%2B.Shardpool.io.zip)


Remember you will see small gaps for the ZIL switch like the photo. That is completely normal

![Screenshot_20230129_080109_Hive OS](https://user-images.githubusercontent.com/38668405/215311262-97f57693-a5f3-416a-ba30-c9c121df4269.jpg)




