We will try to explain how to mine solo GRAM or CHAPAS or any other TON POW Coin.

You will need to run the tonbridge compilation, there it a **start.sh ** file that run all the solution. You will need to edit the givers. At the moment of this document we have 100 and 1000 Givers in CHAPAS and 100 Givers GRAM.

Givers for CHAPAS:

https://github.com/ChipiCoin/ChipiCoinGpuMiner/blob/main/givers.js
https://github.com/ChipiCoin/ChipiCoinGpuMiner/blob/main/givers.ts

Givers of GRAM:

https://github.com/TrueCarry/JettonGramGpuMiner/blob/main/givers.js
https://github.com/TrueCarry/JettonGramGpuMiner/blob/main/givers.ts

In case you want to mine another POW Coin just update your givers.

In start you will see something like that. Edit the value givers to select 100 or 1000

`while true; do
  node send_universal.js --api tonapi --givers 1000 --timeout 5
  sleep 1;
done;
`

We recommend to use TONAPI as connection to the TON Network: you can create and API Account at: https://tonconsole.com/

We need to Create config.txt in the folder or in HiveOS and mmpOS we can pass it as parameter:

The config file should be like:

SEED=word1 word2 ... until the 24
TONAPI_TOKEN=API_TOKEN_FROM_TONCONSOLE.COM

Remember to have activated v4r2 wallet linked to mnemonic and send some funds there, to active you only need to receive 0.1 TON and send 0.1
You will need to install nodejs [https://nodejs.org](https://nodejs.org/en). 

To Install nodejs in mmpOS and HiveOS Beta with Ubuntu 20.04:

`curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && apt-get install -y nodejs`

To Install nodejs in HiveOS Ubuntu 18.04:

`curl -fsSL https://deb.nodesource.com/setup_16.x | bash - && apt-get install -y nodejs`

And you will need to have found in the TON Wallet, each try to get a block cost 0.05 TON.

In lolMiner you will only need to put pool as `http://ip` where start.sh is running and `--ton-mode 5`
To configure as a custom miner de Ton Bridge, you can add in EXTRA CONFIG ARGUMENTS all the config.txt information like in the next photo: 

`SEED=word1 word2 ... until the 24`
`TONAPI_TOKEN=API_TOKEN_FROM_TONCONSOLE.COM`

![image](https://github.com/Lolliedieb/lolMiner-releases/assets/38668405/520d04c3-e5ae-433a-9aba-f1e1db271e91)


[tonbridgechapas-1.0.tar.gz](https://github.com/Lolliedieb/lolMiner-releases/files/15048277/tonbridgechapas-1.0.tar.gz)
[tonbridgegram-1.0.tar.gz](https://github.com/Lolliedieb/lolMiner-releases/files/15048278/tonbridgegram-1.0.tar.gz)


mmpOS JSON Profile for the TONBRIDGE (Many thanks to the great team of mmpOS): 
[export_Tonbridge-chapas.json](https://github.com/Lolliedieb/lolMiner-releases/files/15048283/export_Tonbridge-chapas.json)


