We have developed a script with the help of [hashrate.no](https://hashrate.no/) to check which is the most profitable algo each 60min. It will don't change OC at the moment.

To run Autoswitch in Simplemining we will need to install the script of the autoswitch in the folder of lolMiner.

To configure it later we will need to go to lolMiner-v1.66 configuration and add the information like

ALGO,POOL,USER,HASHRATE or DUALALGO,POOL,USER,DUALPOOL,DUALUSER,Hashrate,Dualhashrate and always a space to go to next algo, like the next example:

![image](https://user-images.githubusercontent.com/38668405/215259633-ab6045cf-9bb2-4504-b074-cbad2d1e0306.png)

`MWC,mwc.2miners.com:1111,https://mwcproxy.bitforex.com/3044133,8 GRIN,grin.2miners.com:3030,grin1n26np6apy07576qx6yz4qayuwxcpjvl87a2mjv3jpk6mnyz8y4vq65ahjm,5 CTXC,ctxc.2miners.com:2222,0xa0fcc814850eff5e51f3385a9f4ce249365afa0f,5 BTG,btg.2miners.com:4040,AMtQQCY3oEPnNxVEDezm8wvQnWYHkQxo3m,86 BEAM,beam.2miners.com:5353,2df1568ab0cc340dedf1f3cf75af71dc90878fe5274e6243681e3bdfd8da09d91df,285 AE,pool.eu.woolypooly.com:20000,ak_2KWftbVHx4yHKoEADxz6Ub25XChBQMWiTZa99HTvYod7bJewtc,81 ETHW+ALPH,ethw.2miners.com:2020,1KJMiHwZnZHAAUxiqAKNSvVjpnB1cQ1RH4,de.alephium.herominers.com:1199,1EBjNbVAnvaVg5Z5SMRR1FaSBTJUQz1PJjCxCT6tzCDJW,622,6 ETC+ALPH,etc.2miners.com:1010,0xa0fcc814850eff5e51f3385a9f4ce249365afa0f,de.alephium.herominers.com:1199,1EBjNbVAnvaVg5Z5SMRR1FaSBTJUQz1PJjCxCT6tzCDJW,622,6 KAS,pool.woolypooly.com:3112,kaspa:qrlzhx6c89khwm4pecdklu40350c7v437ndhd6k2fecthg0x8pz9zcl3crecu,50`

Write it in a Notepad and later paste it to the flighsheet.

All possible algos at the moment are:

AE
ALPH
BEAM
BTG
CTXC
ERG
ETC
ETC+ALPH
ETC+KAS
ETHF
ETHF+ALPH
ETHF+KAS
ETHW
ETHW+ALPH
ETHW+KAS
FLUX
GRIN
KAS
MWC
NEXA
NH-Autolykos
NH-Beam
NH-Etchash
NH-Etchash+ALPH
NH-Etchash+KAS
NH-Ethash
NH-Ethash+ALPH
NH-Ethash+KAS
NH-ZelHash
Nicehash Example:
Algo Nicehash(becareful with capital letters),pool of nicehash (we used ssl), your BTC Wallet same in all algos, hashrate

`NH-Autolykos,ssl://autolykos.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,850 NH-Etchash,ssl://etchash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330 NH-Ethash,ssl://daggerhashimoto.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330 NH-Beam,ssl://beamv3.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,180 NH-ZelHash,ssl://zelhash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,1800 NH-Zhash,ssl://equihash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,2000`

# **Nicehash Example:**
Algo Nicehash(becareful with capital letters),pool of nicehash (we used ssl), your BTC Wallet same in all algos, hashrate

`NH-Autolykos,ssl://autolykos.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,850`

`NH-Etchash,ssl://etchash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330`

`NH-Ethash,ssl://daggerhashimoto.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,330`

`NH-Beam,ssl://beamv3.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,180`

`NH-ZelHash,ssl://zelhash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,1800`

`NH-Zhash,ssl://equihash.auto.nicehash.com:443,3DX5Q3qAPQih9vHPzXQH7nexGAJLpnRKSB,2000`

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

`ETHF+ALPH,eth-de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,de.alephium.herominers.com:1199,18VSc5aofZqSaVNh88Ekbs5cyoWyBYWXAYScH8JNAXC4K,397,1.431/400/0.1`

`ETHF+KAS,eth-de.ethf.herominers.com:1204,0x7CC61882a1aC122E39Fa56451e3AAC52F9daDb84,pool.woolypooly.com:3112,kaspa:qzl08nu05y7qjxd4z539asuc56hmz9qkkl9rxhqyyxac7cyzdevqx359jw54g,397/800/0.1,2681`

`FLUX,de.flux.herominers.com:1200,t1XVqNndKuCJyD2dF3Dfo9TAu69JoMaTf3S,280/700/0.1`

# ANY ALGO + ZIL Mining Example:
We just need to add ZIL as coin like ZIL,pool,wallet,{OC}

Tested with Shardpool.io, others pools need to be check.

That will mine KAS + ZIL:

`KAS,de.kaspa.herominers.com:1206,kaspa:qq55pn8xu2e46vcnmsqajrh2urhaarad3aa9jj02qal4ev4kv49evdqcp8pct,{--cclk 1740 --mclk 810 --coff 220}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1500 --moff 1500}`

That will mine NEXA + ZIL:

`NEXA,acc-pool.pw:16011,nexa:nqtsq5g5gxd0q7fpn3m97mp5rt9jc0v27kzvmph5qk4zhqvs,{--cclk 1500 --mclk 5000 --coff 200}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1500 --moff 1500}`

That will mine FLUX + ZIL:

`FLUX,de.flux.herominers.com:1200,t1XVqNndKuCJyD2dF3Dfo9TAu69JoMaTf3S,{--cclk 1500 --mclk 5000 --coff 200}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1500 --moff 1500}`

That will mine ERGO + ZIL:

`ERG,auto.richpool.pro:1557,9ej5D5F5f2MWG6qnXSsKWAutcd25ooZwuSxCV45cLHLNSoaQ87f,{--cclk 1500 --moff 1000}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1500 --moff 1500}`

That will mine BEAM + ZIL:

`BEAM,beam.2miners.com:5252,fb5990d0ab7dd980f6480afea116a6337a799c2007470d2093db09b207e307ae0,{--cclk 1500 --moff 500}`

`ZIL,eu1-zil.shardpool.io:3333,zil12udfg3u8tplknlta9rfjwnf9hdpr7svk2rvl2f,{--cclk 1500 --moff 1500}`


Remember you will see small gaps for the ZIL switch like the photo. That is completely normal

# How to install the scritp from a Shell. First Pause the mining and Remember to change Group Config:


`cd /tmp && sudo rm -rf lolMine* && sudo wget https://github.com/Lolliedieb/lolMiner-releases/files/10530861/lolMinerSMOS.tar.gz && sudo tar -xvf lolMinerSMOS.tar.gz && cd /root/miner_org/ && tar -xvf lolminer-v1.66.tar.gz && mv lolminer-v1.66.tar.gz lolminer-v1.66.tar.gz.old && sudo mv lolminer-v1.66/lolMiner lolminer-v1.66/lolMinerBin && sudo mv /tmp/lolMiner lolminer-v1.66/ &&  sudo mv /tmp/zilminer lolminer-v1.66/ && tar -zcvf lolminer-v1.66.tar.gz lolminer-v1.66`

![image](https://user-images.githubusercontent.com/38668405/197198279-1ac54af4-53a2-4595-b396-c977c7ad5642.png)

[lolMinerSMOS.tar.gz](https://github.com/Lolliedieb/lolMiner-releases/files/10530861/lolMinerSMOS.tar.gz)






# How to uninstall the scritp from a Shell. First Pause the mining and Remember to change Group Config:
`rm /root/miner_org/lolminer-v1.66.tar.gz`


