Recuerda que en caso de que actualices utilizando un USB 2.0 podría tardar mucho tiempo, normalmente los USB 3.0 son bastante rápidos y los HDD y SSD los más rápidos.

# MMPOS Nvidia Driver
Sencillamente ir y seleccionar Remote Console o usar ssh con putty.

![image](https://user-images.githubusercontent.com/38668405/160089946-a67ed8d9-2070-4742-99e6-67e033cfff5e.png)

* Usuario es _miner_
* Password por defecto es _mmpOS_

![image](https://user-images.githubusercontent.com/38668405/160090038-484c3419-86ae-412f-b255-52d7881b1afd.png)

Escribir _mmp nvidia-install_

![image](https://user-images.githubusercontent.com/38668405/160090326-e93c5d3c-bd3a-4988-9cd7-bfcd8d25c9d3.png)

Se recomienda para LHR utilizar 470.103.01 (opción 2 (por defecto)) o la opción 4 la última Nvidia 510.xx, en caso de tener 3060v1 entonces por favor seleccione 460.39

# HiveOS Nvidia Driver

Hay dos formas de hacerlo:
* Ejecutar el comando y escribir directamente _nvidia-driver-update 470.103.01_ de esa manera no podemos ver lo que está pasando y no sabemos si hay un problema

![image](https://user-images.githubusercontent.com/38668405/160092675-2b04a1fb-04b0-49df-aca5-8045f654c800.png)


* La segunda opción es abrir un Hive Shell para controlarlo mejor.

![image](https://user-images.githubusercontent.com/38668405/160092082-2b903097-91d3-486c-a6cc-59625debc634.png)

Debemos hacer clic en la nueva línea azul que muestra Hive Shell

![image](https://user-images.githubusercontent.com/38668405/160093259-e0006f3a-e729-4ce6-b094-536d3acc7fc6.png)

Y busca en las nueva ventana la línea azul y haz clic en ella:

![image](https://user-images.githubusercontent.com/38668405/160093456-3cb57420-a499-400e-becb-90cc2ac027e6.png)

Escriba _nvidia-driver-update 470.103.01_ tardará, dependiendo de su Disco Duro y también se quedará parado un tiempo en el DKMS al 5%.

![image](https://user-images.githubusercontent.com/38668405/160093888-0021fe26-f0bd-4a80-88e6-a45c64227d38.png)

En caso de que quieras poner los drivers para el 3060v1 escribe _nvidia-driver-update 460.39_

# RaveOS Nvidia Driver

Tendremos que actualizar la imagen o bajarla desde la consola:

![image](https://user-images.githubusercontent.com/38668405/160096728-79e35320-87d0-444b-87c1-c0fdb502f4f5.png)

Luego escribe en la consola _upgrade -b 8795-2045_ para tener los drivers Nvidia 510.54

En caso de querer poner los drivers para el 3060v1 hay que hacer downgrade y hay que teclear _upgrade -b 8593-1863_

