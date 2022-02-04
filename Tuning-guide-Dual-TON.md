The algorithm ETHASH/ETCHASH/UBQHASH are memory dependence, and the algorithm TON is Core dependence.

A good basis to start it is to use our actual OC Profile for Ethash, for Nvidia and AMD.
## **Remember increase Core will increase Watts, check that your PSU is prepared.**

If you want to increase your TON Speed, you just need to increase the Core of the GPUs, we can see in the next photo a 3070 example how Speed of TON increase according to the increase of the Core of the GPU. ETH remaings the same speed but TON increases.

![Core Increase](https://i.ibb.co/tX4PkPY/Core-Increase.jpg)

* 3070 Core 765 Mhz gives = 658Mhs in TON meanwhile ETH is the same
* 3070 Core 975 Mhz gives = 945Mhs in TON meanwhile ETH is the same

### Nvidia
| GPU           | Core  |
| ------------- | -------------|
| 1660 Super    | 1050 - 1560 |
| 1660 TI       | 1050 - 1560 |
| 2060          | 1050 - 1560 |
| 2060 Super    | 1050 - 1560 |
| 2070          | 1050 - 1560 |
| 2070 Super    | 1050 - 1560 |
| 2080          | 1050 - 1560 |
| 2080 Super    | 1050 - 1560 |
| 2080 TI       | 1050 - 1560 |
| 3050          | 1500 - 1800 |
| 3060          | 1440 - 1800 |
| 3060 TI       | 1350 - 1800 |
| 3060 TI LHR   | 1350 - 1800 |
| 3070          |  750 - 1500 |
| 3070 LHR      |  750 - 1500 |
| 3070 TI       |  900 - 1250 |
| 3080          | 1020 - 1500 |
| 3080 LHR      | 1200 - 1500 |
| 3080 TI       | 1200 - 1500 |
| 3090          | 1080 - 1500 |

**Memory** use your actual ETH/ETC/UBQH Values

**Power Limit** is very important, we shouldn't limited or at least put a higher value that Core working doesn't get that value. Why? because with the LHR we will get locks in the LHR detection. Also, in normal GPUs it could complete reduce the the TON efficiency. It is better to reduce the Core that to limit by the Power Limit.

### AMD
| GPU           | Core  |
| ------------- | -------------|
| 470           | 1100 - 1300 |
| 480           | 1100 - 1300 |
| 570           | 1100 - 1300 |
| 580           | 1100 - 1300 |
| 590           | 1100 - 1300 |
| 5500XT        | 1050 - 1250 |
| 5600XT        | 1250 - 1550 |
| 5700          | 1350 - 1550 |
| 5700XT        | 1350 - 1550 |
| 6600          | 1000 - 1750 |
| 6600XT        | 1100 - 1750 |
| 6700XT        | 1250 - 1750 |
| 6800          | 1250 - 2000 |
| 6800XT        | 1250 - 2000 |
| 6900XT        | 1250 - 2000 |

**Memory** use your actual ETH/ETC/UBQH Values

**Core Voltage**, remember to increase it if you increase your Core Value. If you don't do it GPUs will crash.

**Remember, each change of a Core Value, need to restart the miner to see the effect.**

