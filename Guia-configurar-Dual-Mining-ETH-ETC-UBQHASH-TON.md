Esta guía mostrará cómo minar la minería dual real. Estamos hablando de cómo minar ETH/ETC/UBQHASH y TON al mismo tiempo.

En primer lugar se necesita como mínimo lolMiner 1.43 y necesitamos que el sistema operativo Linux haya actualizado su interfaz para mostrar la configuración de minería dual. 

También debemos tener en cuenta que nuestra fuente de alimentación sea capaz de soportar algunos vatios extra.

Esto es lo que obtendremos después de configurarlo.

![DUALTON](https://i.ibb.co/rFgLCKW/dualton.jpg)

Sólo tienes que configurar tu hoja de vuelo/perfil/cartera/monedero normal de ETH/ETC/UBQHASH e ir:

![MinerSetup](https://i.ibb.co/34835Bv/Hive-OSSetup.jpg)

![Extra Arguments](https://i.ibb.co/DDFv1Qs/Hive-OSExtra-Arguments.jpg)

Ahí debemos añadir:
* Tonwhales.com
_--dualmode TONDUAL --dualpool https://pool.services.tonwhales.com --dualuser Tu_Ton_Wallet_
* Ton-pool.com
_ -- dualmode TONDUAL --dualpool https://next.ton-pool.com --dualuser Tu_Ton_Wallet_
* Toncoinpool.io
_--dualmode TONDUAL --dualpool wss://pplns.toncoinpool.io/stratum --dualuser Tu_Ton_Wallet_

**MMPOS:** Go to Miner Profiles , Gestionar Perfiles y Avanzado y seleccionar Segunda Moneda, y los argumentos:

![mmpOS Manage](https://i.ibb.co/KyG5JKj/MMPOSManage.jpg)

![mmpOS Manage Advanced](https://i.ibb.co/80DnCz2/MMPOSManage-Advanced.jpg)

* Tonwhales.com
_--algo ETHASH --pool %pool_server%:%pool_port% --user %user% --apiport %api_port% --worker %rig_name% --log off --dualpool https://pool.services.tonwhales.com --dualuser Tu_Ton_Wallet_
* Ton-pool.com
_--algo ETHASH --pool %pool_server%:%pool_port% --user %user% --apiport %api_port% --worker %rig_name% --log off --dualpool https://next.ton-pool.com --dualuser Tu_Ton_Wallet_
* Toncoinpool.io
_--algo ETHASH --pool %pool_server%:%pool_port% --user %user% --apiport %api_port% --worker %rig_name% --log off --dualpool wss://pplns.toncoinpool.io/stratum --dualuser Tu_Ton_Wallet_

![Results](https://i.ibb.co/QmhvxWc/MMPOSResult.jpg)

**RaveOS:** Únicamente seleccionar la pool de ETH/ETC/UBQH en tu monedero y hacer click en el lápiz de lolMiner 1.43

![RaveOS Pool](https://i.ibb.co/373N7z7/Rave-OSPool.jpg)

Ahí debemos añadir:
* Tonwhales.com
_--dualmode TONDUAL --dualpool https://pool.services.tonwhales.com --dualuser Your_Ton_Wallet_
* Ton-pool.com
_ -- dualmode TONDUAL --dualpool https://next.ton-pool.com --dualuser Your_Ton_Wallet_
* Toncoinpool.io
_--dualmode TONDUAL --dualpool wss://pplns.toncoinpool.io/stratum --dualuser Your_Ton_Wallet_

![RaveOS Save](https://i.ibb.co/3sgXSGb/Rave-OSExtra.jpg)