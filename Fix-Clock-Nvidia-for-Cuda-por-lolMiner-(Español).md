Para fijar el reloj de la tarjeta gráfica usando directamente lolMiner, esto está únicamente disponible para Nvidia Turing y Ampere. Recordar que los pasos del Core Clock son de 15Mhz en 15Mhz.

Esto únicamente se aplicará si el Límite de Potencia es lo suficientemente alto para la carga a la misma.
 
Solo hay que usar --cclk separado por comas. * se utiliza para omitir la GPU. 

--cclk * ,* ,* ,855,* ,* ,* ,* 

That will apply 855 Core Fix to GPU 3

![Core Fix ](https://i.ibb.co/6tmKgVH/inflated.jpg)


Values: 
| GPU        | Range       | 
| ------------- |:-------------:| 
| 1660s | 1020 - 1080 |
| 1660ti | 1020 - 1080 |
| 2060 | 1000 - 1050 |
| 2070 | 1000 - 1050 |
| 2080 | 1110 - 1160 |
| 2080ti | 1020 - 1080 |
| 3060 (1) | 1070 - 1120 |
| 3060v1 Linux | 1410 - 1500 |
| 3060v2 Linux | 1410 - 1500 |
| 3060ti | 1320 - 1370 |
| 3060ti LHR | 1410 - 1500 |
| 3070 | 735 - 785 |
| 3070LHR | 825 - 885 |
| 3070ti | 900 - 990 |
| 3080 | 1020 - 1080 |
| 3080LHR | 1080 - 1170 |
| 3080TI | 1080 - 1170 |
| 3090 | 1080 - 1170 |

_Note: Very high Memory OC need higher Clock_

(1) Windows with 470.05 Drivers