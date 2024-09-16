That guide will show how to mine real dual mining. We are talking how to mine ETH/ETC/UBQHASH and TON at the same time in this 3 OS:

* **HiveOS**
* **MMMPOS**
* **RaveOS**

First of all you need minimum lolMiner 1.53 and we need that the Linux OS has updated his interface to show the dual mining configuration. 
Line to add to lolMiner:

--dualmode KASPADUAL --dualpool KASPA_POOL --dualuser YOUR_KASPA_WALLET

Pools
EU: acc-pool.pw:16061 or 162.55.7.43:16061
US: ca.acc-pool.pw:16061 or 144.217.11.196:16061
Rusia: ru.acc-pool.pw:16061 or 185.200.240.114:16061
Asia: hk.acc-pool.pw:16061 or 103.161.224.217:16061

For example:
--dualmode KASPADUAL --dualpool acc-pool.pw:16061 --dualuser kaspa:qr3y4tvkatkr4ujytr89mne202sc43zvwpn4vkywgctqa4gjznv0v0qkm9p3d

Remember lolMiner 1.53 is need it.

mmpOS:

![image](https://user-images.githubusercontent.com/38668405/180090799-d31de66e-65c6-4e72-8d97-8df9b9e89cbb.png)

--algo ETHASH %pool_protocol% --pool %pool_server%:%pool_port% --user %user% --pass %password% --worker %rig_name% --apiport %api_port% --log off --dualmode KASPADUAL --dualpool %pool_server:KAS%:%pool_port:KAS% --dualuser %user:KAS%

HiveOS:

![image](https://user-images.githubusercontent.com/38668405/180090817-6bf862d4-655d-4ae4-8cd5-31cdb6a18dd4.png)

RaveOS:

![image](https://user-images.githubusercontent.com/38668405/180090839-2b1d279d-0f24-4238-a7e3-94ad5b7a5ed9.png)

The Tunning takes around 4–5Min you can also use — dualfactor. Remember Kaspa is mainly Core, so increase Core and Votlage Core to mine more Kaspa, but that will increase Watts too.

![image](https://user-images.githubusercontent.com/38668405/180090859-f92c86fe-e596-45bc-af44-bf52ccd2d53f.png)


