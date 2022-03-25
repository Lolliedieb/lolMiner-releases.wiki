Remember that in case you update using a USB 2.0 it could take really a long time, normally USB 3.0 are quite fast and HDD and SSD the faster.

# MMPOS Nvidia Driver
Just go to select Remote Console or use a ssh with putty.

![image](https://user-images.githubusercontent.com/38668405/160089946-a67ed8d9-2070-4742-99e6-67e033cfff5e.png)

* User is _miner_
* Password by default is _mmpOS_

![image](https://user-images.githubusercontent.com/38668405/160090038-484c3419-86ae-412f-b255-52d7881b1afd.png)

Type _mmp nvidia-install_

![image](https://user-images.githubusercontent.com/38668405/160090326-e93c5d3c-bd3a-4988-9cd7-bfcd8d25c9d3.png)

It is recommended for LHR to use 470.103.01 (option 2 (Default)) or option 4 the lastest Nvidia 510.xx, in case you have 3060v1 then please select 460.39

# HiveOS Nvidia Driver

There are two ways of doing it:
* Run Command and write directly _nvidia-driver-update 470.103.01_ that way we can not see what's happening and we don't know if there is a problem

![image](https://user-images.githubusercontent.com/38668405/160092675-2b04a1fb-04b0-49df-aca5-8045f654c800.png)


* The 2nd option is to open a Hive Shell to control it better.

![image](https://user-images.githubusercontent.com/38668405/160092082-2b903097-91d3-486c-a6cc-59625debc634.png)

We should click in the new blue line that shows Hive Shell

![image](https://user-images.githubusercontent.com/38668405/160093259-e0006f3a-e729-4ce6-b094-536d3acc7fc6.png)

And search in the new windows for the blue line and click on it:

![image](https://user-images.githubusercontent.com/38668405/160093456-3cb57420-a499-400e-becb-90cc2ac027e6.png)

Type _nvidia-driver-update 470.103.01_ it will take time, depending on your Hard Disk and it will also get sometime in the DKMS at 5%.

![image](https://user-images.githubusercontent.com/38668405/160093888-0021fe26-f0bd-4a80-88e6-a45c64227d38.png)

In case you want to put the drivers for 3060v1 type _nvidia-driver-update 460.39_.

# RaveOS Nvidia Driver

We will need to update the image or downgrade the image from the console:

![image](https://user-images.githubusercontent.com/38668405/160096728-79e35320-87d0-444b-87c1-c0fdb502f4f5.png)

Then type in the console _upgrade -b 8795-2045_ to have Nvidia Drivers 510.54

In case you want to put the drivers for 3060v1 you need to downgrande and you need to type _upgrade -b 8593-1863_

