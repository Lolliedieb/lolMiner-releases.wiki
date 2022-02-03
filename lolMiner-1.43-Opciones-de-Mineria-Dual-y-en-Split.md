lolMiner 1.43 amplía las posibilidades de ejecutar el minero con dos conexiones de usuario en comparación con las versiones anteriores.
Esta página documenta las posibilidades ofrecidas y cómo configurar los parámetros.

Todos los métodos que se presentan a continuación tienen en común que requieren que se configure una segunda conexión del stratum. Para ello existen los parámetros comunes, que se comportan exactamente igual que sus homólogos para la minería simple, pero para configurar la conexión secundaria:

| Parametros    | Descripción  |
| ------------- | -------------|
| --dualpool    | dirección y puerto de la 2a connexión |
| --dualuser    | billetera/monedero de la 2a connexión  |
| --dualworker  | (opcional) nombre del minero de la 2a connexión  |
| --dualtls     | (opcional) activar o desactivar el tls de la 2a connexión|
| --dualpass    | (opcional) password de la 2a connexión  |
| --dualdevices | (opcional) opción para seleccionar que gráficas usan la 2a connexión  |
 
## Dual Mining: Eth/Etc o Ubiq + Ton
En este modo el minero minará Eth, Etc o Ubiq en tu conexión primaria y minará Ton en paralelo en la segunda conexión. De este modo, el segundo algoritmo utilizará las capacidades no utilizadas de su GPU. La velocidad de minado del algoritmo secundario se ajusta a tu configuración de overclock al iniciar el minero, para no reducir la velocidad del primer algoritmo indebidamente. La conexión primaria para este modo dual necesita ser configurada igual que para la minería normal Eth/Etc o Ubiq, mientras que las opciones --dual se utilizan para configurar la conexión para la minería Ton.

Utilice --dualmode TONDUAL para activar este modo.

El parámetro --dualdevices no tiene sentido para este modo.

![DUALTON](https://i.ibb.co/rFgLCKW/dualton.jpg)

## Split Mhs para Eth/Etc o Ubiq
En este modo el minero dividirá la velocidad de las GPUs a dos conexiones sin ejecutar realmente dos algoritmos. Esto es útil para los equipos de minería de varios propietarios o para aplicar una pequeña cuota propia en caso de alojamiento de minería. Los algoritmos primarios necesitan ser configurados sólo para la minería normal de un solo stratum.

Utilice --dualmode SPLIT-D para activar este modo, donde D es un número de punto flotante que indica el % de la tasa de hash que debe ir a la segunda conexión. 

Por ejemplo --dualmode SPLIT-30.5 pondrá el 69.5% de la velocidad total de minado a la primera y el 30.5% de la velocidad total de minado a la segunda conexión. 

![SPLITD](https://i.ibb.co/VL183WW/splitd.jpg)

## Minado Secuencial Eth/Etc or Ubiq + ZIL
Zilliqa (Zil) es una blockchain que sólo tiene ventanas PoW limitadas y oportunas, que están activas aproximadamente cada dos horas. Algunos de sus pools de minería permiten minar Ethash - o un derivado de él - y pasar las acciones de estos algoritmos a otro pool. Aunque esto funciona bien en general, tiene cierto impacto negativo en la latencia del trabajo de Ethash mientras no hay minería de Zil. 

Para mitigar esta situación, lolMiner permite evitar el pool de minería Zil y enviar acciones Eth/Etc o Ubiq directamente a su pool, mientras la conexión Zil está escuchando y esperando la próxima ventana de minería Zil - para cambiar en el momento adecuado.  La conexión primaria para este modo dual necesita ser configurada igual que para la minería Eth/Etc o Ubiq normal. Las opciones mencionadas anteriormente para las opciones secundarias se utilizarán para el pool Zil.

Utilice --dualmode ZIL para activar este modo.

![DUALZIL](https://i.ibb.co/kJSj1GH/dualzil.jpg)

## Minar dos algoritmos en GPUs diferentes
En este modo, lolMiner 1.43 puede minar dos algoritmos cualquiera, pero en diferentes GPUs. Esto puede ser útil en configuraciones de equipos mixtos, por ejemplo, cuando hay algoritmos ideales para su GPU que tienen diferentes requisitos de memoria. 

Utilice --dualmode <2oAlgoritmo> para utilizar este modo. Asegúrese de que <2oAlgoritmo> es un parámetro, que si no sería aceptado por --algo como parámetro de minería primario. 

En este modo --dualdevices controla qué GPUs cambiarán al 2º algoritmo en lugar de minar el primario. El valor por defecto es "4G", lo que significa que el minero intenta poner todas las tarjetas con 4 GByte o menos de memoria al 2º algoritmo. Tenga en cuenta que --dualdevices describe un subconjunto de --devices, por lo que una tarjeta que minará el 2º algoritmo necesita estar activada en ambos parámetros. 

![DUAL ALGO](https://i.ibb.co/NxN0wr5/dualalgo.jpg)