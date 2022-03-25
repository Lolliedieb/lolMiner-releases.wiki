## Parámetros extra (Dual Mining, Worker, Modo Zombie, Dual Kernel CUDA, ...)

* [Guía Dual](https://github.com/Lolliedieb/lolMiner-releases/wiki/lolMiner-1.43-Opciones-de-Mineria-Dual-y-en-Split)
* [Guía para configurar Dual Mining ETH/ETC/UBQH + ALPH](https://github.com/Lolliedieb/lolMiner-releases/wiki/Gu%C3%ADa-para-configurar-Dual-Mining-ETH-ETC-UBQH---ALPH)
* [Guía para configurar Dual Mining ETH/ETC/UBQH + TON](https://github.com/Lolliedieb/lolMiner-releases/wiki/Guia-configurar-Dual-Mining-ETH-ETC-UBQHASH-TON)

**--worker arg** arg le permitirá especificar el nombre del trabajador de su equipo.

**--devices arg** arg te permite seleccionar las GPU a usar separadas por commas como _--devices 0,1,3,4_ solo seleccionar las GPU 0,1,3,4 y saltará la 2

**--ethstratum arg** arg = `ETHPROXY` o `ETHV1`, este modo de estrato Ethash. Opciones disponibles: `ETHPROXY`: Ethereum Proxy y `ETHV1`: EthereumStratum/1.0.0 (Nicehash), cuando estés minando en modo dual, puedes seleccionar `--ethstratum ETHPROXY,ETHV1`, eso hará que la 2ª conexión el ETH o ETC utilice la conexión Nicehash. Útil para minar dual ETH + ZIL cuando el pool de ETH es Nicehash.

**--tstop** para detener cualquier operación de minería en una GPU a la temperatura dada.  _--tstop 75_ para detener el minado de esa GPU a 75C

**--tstart** para permitir un reinicio de la tarjeta por debajo de una temperatura menor _--tstart 50_ Reiniciará el minado de esa GPU a 50C

**--tmode edge/junction/memory** para aplicar el esquema a la temperatura del borde (chip), de la unión (hotspot) o de la memoria. Si una GPU no tiene los sensores requeridos, la temperatura del chip se utilizará como respaldo - si no hay sensores disponibles, los parámetros serán ignorados.

**--statsformat extended** es una forma rápida de mostrar un bonito reporte de estadísticas

**--dagdelay [=arg(=0)]** (=-1) Retraso entre la creación de los buffers DAG para las GPUs. Los valores negativos permiten la generación en paralelo (por defecto).

**--cclk arg (=*)** El reloj del núcleo utilizado para las GPUs NVidia, las tarjetas se separan con una coma. "*" puede ser usado para omitir una tarjeta. Sólo para Nvidia Ampere y Turing

**--watchdog off/exit/script** Las opciones son:

_off_ esto no hará nada excepto imprimir un mensaje. Si sólo una tarjeta se ha estrellado y no todo el controlador, esto significa que las otras tarjetas seguirán minando.

_exit_ esto cerrará el minero con un código de salida de 42. Esto puede ser recogido por el script .sh o .bat que inició el minero (un ejemplo se proporciona en mine_eth.sh y mine_eth.bat) para que el minero se reinicie después de algunos segundos de pausa. Esta es la opción recomendada para las tarjetas Nvidia.

_script_ Con esta opción el minero llamará a un script externo (la ruta por defecto es el directorio de trabajo actual y allí emergency.sh / .bat), que puede ser configurado con --watchdogscript. En el momento en que el script es llamado el propio minero saldrá. El script debe encargarse de reiniciar el equipo o informar al sistema operativo de lo que debe hacer. Dado que este era el comportamiento por defecto en las versiones anteriores también lo es. En caso de que el script no pueda ser encontrado, se imprimirá un error y el minero continuará como con --watchdog off.

**--silence** Para modificar la información de pantalla:
* --silence 0 (default)

![image](https://user-images.githubusercontent.com/38668405/160102265-b9e6ec1a-d092-4652-b016-c6dcd3f461c7.png)

* --silence 1 (sin información de jobs )

![image](https://user-images.githubusercontent.com/38668405/160102335-563f556a-32cd-4a61-9a35-b62080c0c68f.png)

* --silence 2 (sin información de jobs y shares)

![image](https://user-images.githubusercontent.com/38668405/160102408-b5863fd8-50fa-4d02-87b5-1294f76d50f1.png)

* --silence 3 (solo stats)

![image](https://user-images.githubusercontent.com/38668405/160102453-b8b9926a-997e-417b-b691-0fad5327bffa.png)

