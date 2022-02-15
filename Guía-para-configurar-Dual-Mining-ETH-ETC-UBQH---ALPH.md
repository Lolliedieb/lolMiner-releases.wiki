Esta guía mostrará cómo minar la minería dual real. Estamos hablando de cómo minar ETH/ETC/UBQHASH y ALPH(Alephium) al mismo tiempo.

En primer lugar se necesita como mínimo lolMiner 1.45 y necesitamos que el sistema operativo Linux haya actualizado su interfaz para mostrar la configuración de minería dual para HiveOS, MMPOS y RaveOS.

También debemos tener en cuenta que nuestra fuente de alimentación sea capaz de soportar algunos vatios extra.

Esto es lo que obtendremos después de configurarlo.

Sólo tienes que configurar tu hoja de vuelo/perfil/cartera de ETH/ETC/UBQHASH normal y entrar en:

**HiveOS:** Entra en Setup Miner Config y escribe en Extra config arguments.

![image](https://user-images.githubusercontent.com/38668405/154074017-2aee42bf-53de-4e41-bf71-dbea7d7908f8.png)

* Herominers.com:
_--dualmode ALEPHDUAL --dualpool de.alephium.herominers.com:1199 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* Woolypooly.com:
_--dualmode ALEPHDUAL --dualpool pool.eu.woolypooly.com:3106 --dualworker %WORKER_NAME% --dualuser yourwallethere_
* Metapool.tech:
_--dualmode ALEPHDUAL --dualpool eu.pool.metapool.tech:20032 --dualworker %WORKER_NAME% --dualuser yourwallethere_

![image](https://user-images.githubusercontent.com/38668405/154075517-6fdd2f54-9673-414f-8c4b-aadd97ff2e5d.png)

**MMPOS:** Vaya a Miner Profiles , administre Profile y Advanced y seleccione la Secondary Coin, y en los argumentos:
![image](https://user-images.githubusercontent.com/38668405/154078424-216c1eee-94e3-431e-97a0-3ab0aec0603a.png)
![image](https://user-images.githubusercontent.com/38668405/154078576-face2dc6-fbd0-4a9d-a934-05c9d07bc7fa.png)

Utilizamos marcadores de posición para que todo sea automático:

![image](https://user-images.githubusercontent.com/38668405/154087565-85d439f2-dd69-40ba-bbde-aa65669e3cd6.png)

`--algo ETHASH --pool %pool_server%:%pool_port% --user %user% --pass %password% --worker %rig_name%%miner_id% --dualmode ALEPHDUAL --dualpool %pool_server:ALPH%:%pool_port:ALPH% --dualuser %user:ALPH% --dualworker %rig_name%%miner_id% --apiport %api_port% --log off`

**RaveOS:** Sólo tienes que seleccionar nuestra piscina en nuestra cartera y hacer clic en el lápiz de lolMiner 1.45:

![image](https://user-images.githubusercontent.com/38668405/154083489-ba2e51f0-acc1-4e9e-9ddc-ac323d069375.png)

There we should add for:

![image](https://user-images.githubusercontent.com/38668405/154084123-80f75a73-1ec3-4d52-afdb-08706df0b363.png)

* Herominers.com:
_--dualmode ALEPHDUAL --dualpool de.alephium.herominers.com:1199 --dualuser yourwallethere_
* Woolypooly.com:
_--dualmode ALEPHDUAL --dualpool pool.eu.woolypooly.com:3106  --dualuser yourwallethere_
* Metapool.tech:
_--dualmode ALEPHDUAL --dualpool eu.pool.metapool.tech:20032  --dualuser yourwallethere_
