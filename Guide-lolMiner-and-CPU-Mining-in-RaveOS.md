

We have create after several request a Custom Miner to mine lolMiner in RaveOS including a CPU Mining for RaveOS. We have choose the most profitable at the moment DERO Coin, with the Uranus AstroBTWv3 Miner to [Whalesburg pool](https://whalesburg.com/pool/dero1). (We will try other miners in case are working better or we receive several requests) and Monero with XMRIG in 2Miners

It is really easy to mine it, just add in the Extra Arguments: A `--dero ` follow by the wallet  `derowallet` to start mining. Remember you can get your dero wallet register in the network or directly from an exchange like Tradeogre. or `--xmr ` follow by Monero wallet

Just install the Custom Miner following the RaveOS Guide: [https://github.com/ravinos/custom_mining#integration-of-the-custom-miner-archive-into-the-raveos](https://github.com/ravinos/custom_mining#integration-of-the-custom-miner-archive-into-the-raveos)

* Custom Miner File Dero: 
[lolminer-1.60-DeroRaveOS.zip](https://github.com/Lolliedieb/lolMiner-releases/files/9746350/lolminer-1.60-DeroRaveOS.zip)
* Custom Miner File XMR (Monero): 
[lolminer-1.61-XMRRaveOS.zip.zip](https://github.com/Lolliedieb/lolMiner-releases/files/9794296/lolminer-1.61-XMRRaveOS.zip.zip)



Example Configurations:

# **lolMiner + DERO**
![image](https://user-images.githubusercontent.com/38668405/194844399-098bde48-e016-4661-8ce8-619d9e4ce604.png)

Just only the wallet including first --dero `--dero dero1qyqrmnf002ayhxkh4j5lw7vw2g6fyjwuvafwstltz3zysax4uxhc7qqqdqrxk`

# **lolMiner + XMR**
![image](https://user-images.githubusercontent.com/38668405/195125063-77a797f7-422d-41b9-9e1f-697bf1fbf2bb.png)
Just only the wallet including first --xmr `--xmr 45SGrpAExC2VYUrwQJAQPSHiuQJTcKY3FX7QcrW3HQFi7essHCvNtNhhj82eRcwwYu9qgKcB3tBjxNaSGSQrETDn6jvK952`

# **lolMiner Dual Mining + DERO**
![image](https://user-images.githubusercontent.com/38668405/195125710-6fb702c3-e75e-4f9c-9ed8-ad80fc7be7e0.png)

Your normal dual configuration and later --dero derowallet `--dualmode KASPADUAL --dualpool acc-pool.pw:16061 --dualuser kaspa:qr3y4tvkatkr4ujytr89mne202sc43zvwpn4vkywgctqa4gjznv0v0qkm9p3d --dero dero1qyqrmnf002ayhxkh4j5lw7vw2g6fyjwuvafwstltz3zysax4uxhc7qqqdqrxk`

# **lolMiner Dual Mining + XMR**
![image](https://user-images.githubusercontent.com/38668405/195125390-c054d0fa-6e6f-44a4-8af7-f2c194b0a891.png)

Your normal dual configuration and later --xmr wallet `--dualmode KASPADUAL --dualpool acc-pool.pw:16061 --dualuser kaspa:qr3y4tvkatkr4ujytr89mne202sc43zvwpn4vkywgctqa4gjznv0v0qkm9p3d --xmr 45SGrpAExC2VYUrwQJAQPSHiuQJTcKY3FX7QcrW3HQFi7essHCvNtNhhj82eRcwwYu9qgKcB3tBjxNaSGSQrETDn6jvK952`

In case you want to check the dero or xmr miner, just open the console and write `screen -r dero` or `screen -r xmr`

![image](https://user-images.githubusercontent.com/38668405/194867733-5d06fe0c-4909-45bf-9706-600aa3e93336.png)

Note: We are not responsable about anything of the Dero Miner is only a help to all the miners request, to just help them in an easy way.