# Que se recomienda para la versión 1.47 

- Es obligatorio utilizar los drivers **470.103.01 o 510.x**. Han resultado ser mucho más estables en el desbloqueo en las pruebas que los controladores más antiguos. [Guía de actualización de controladores Nvidia](https://github.com/Lolliedieb/lolMiner-releases/wiki/Actualizar-Nvidia-Drivers-en-Mining-OS)
- El software del minero necesita aprender ciertos aspectos sobre tus tarjetas con el tiempo para optimizar el mejor ratio de hash del pool equilibrado. La calibración necesaria mejorará con el tiempo, pero las cosas aprendidas son demasiado complejas para mostrarlas o almacenarlas en parámetros. 
- Por lo tanto, en el modo automático el minero puede empezar con una tasa de hash ligeramente más lenta al principio, pero mejorará con el tiempo. En el modo no automático puede que veas más recalibraciones durante la primera hora de minería de lo normal. Si el número se mantiene demasiado alto después de ese punto, baja el valor del % solicitado.
- Como consecuencia: cuanto más tiempo pueda mantenerlo en funcionamiento, mejor - evite reinicios frecuentes del software.
- Trate de mantener su configuración lo más estable posible. Especialmente: Establece relojes que tus GPUs puedan mantener sin entrar en un estrangulamiento térmico. También **utiliza un núcleo de reloj bloqueado** sin límite de potencia para mantener un reloj de núcleo de GPU estable para obtener resultados ideales. Si las GPUs cambian libremente sus relojes y a veces entran en su límite de potencia, se invalidarán muchos datos recogidos y disminuirá mucho la eficiencia del unlocker. Lo mismo se aplica al reloj de la memoria - no lo cambies después de que la calibración haya comenzado. Utiliza el parámetro **--lhrwait** para retrasar la calibración inicial hasta que hayas terminado con tu configuración.
- La configuración inicial toma aproximadamente 3-4 minutos desde el momento en que el DAG fue construido.
- Mantén alejada otra carga de trabajo de tu GPU como, por ejemplo, pantallas conectadas. También el minado de la CPU en paralelo al nuevo unlocker no está probado y podría dar resultados inesperados.

## --lhrtune
El parámetro --lhrtune toma valores % absolutos para fijar un cierto porcentaje de desbloqueo. Si se elige demasiado alto, lolMiner reducirá el valor al máximo posible. El valor será atado a mantener sin importar el número de bloqueos que esto implique. El valor por defecto es "auto" en el que el minero intenta equilibrar el número de bloqueos y recalibraciones con la velocidad a alcanzar, la tasa de hash podría cambiar de vez en cuando en base a la heurística de calidad de desbloqueo. y "off" desactivará la detección de LHR

Ejemplo: `--lhrtune 77.8,off,auto` que intentará conseguir en la GPU0 un 77.8% de desbloqueo, la GPU1 será considerada como NOLHR y la GPU2 intentará conseguir el máximo de desbloqueo


## --mode switch en GPUs Nvidia (también para el control de LHR)
--mode controla el kernel cargado y los modos de operación para las GPUs Nvidia. Las tarjetas AMD actualmente ignoran este parámetro por completo. Puedes establecer un valor para todo el equipo o proporcionar una lista de valores separados por comas para obtener modos individuales para cada tarjeta. Las tarjetas Amd pueden usar cualquier valor por el momento. 

## --mode a
Este es el núcleo más rápido cuando no se aplica ningún límite de potencia. Da un mejor rendimiento especialmente en RTX 3080 y 3090, pero no tanto en las GPUs de menor nivel. Utiliza este modo cuando el consumo de energía no importa de ninguna manera.

## --mode b (por defecto)
Este es un kernel que ahorra energía y es el predeterminado. Buena opción para todas las GPUs Nvidia no LHR y RTX 3060 LHR V1 en el conocido controlador 470.05 beta de Windows. También este modo se utilizará en el modo de glitch.

## Modo de glitch del ventilador para 3060v1
Para todas las GPUs LHR que se iniciaron con uno de los modos LHR y el glitch del ventilador se detecta, la tarjeta dejará el modo LHR para desbloquear el rendimiento completo de la tarjeta. En la mayoría de las situaciones, la aparición del fallo desencadena una caída de la tarjeta que hace que el sistema operativo de minería reinicie el software de minería. La detección de glitch permite minar en modo LHR hasta que aparezca un glitch en una tarjeta. En el siguiente reinicio del software, las tarjetas con glitches minarán con el modo LHR desactivado, mientras que el resto de las tarjetas seguirán minando en su configuración. 
