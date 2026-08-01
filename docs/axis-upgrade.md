# Garmin G3X Touch to Axis Upgrade
---
## High Level Changes
1. HSDB from GDU to GTR205x, GTX 345, GPS 175
2. Remove CAN from GTR205x (per g3xpert)
3. Serial between GTX 345 and GPS 175
4. Extra Power to GDU
5. MapMX now only GPS 175 to G5 (per g3xpert)
6. GDU Update Power
7. Ok to retain TO/GA to GPS and GMC (per g3xpert)


## Specific Changes
1. GDU New Config Module
2. GDU J1011 Pin 3 Bat Power to PPS Power Feed (Big Ring). Inline fuse with Switch in Lower Panel
3. GDU J1011 Swap Pin 6 and Pin 9 RS-232 grounds
4. GDU J1101 Power Splice in Pins 11, 12; Ground Splice Pins 9, 10. 7.5A in Vertical Power
4. GDU J1012 Remove Nav Connext Serial Pins 13, 29, 36
5. GDU J1012 Remove MapMX Serial Pins 14, 30, 35
6. G5 Add MapMX TX Pin 5
6. GDU J1012 Remove Transponder Serial Pins 24, 41, 44
7. GDU J1012 Remove Jumper between Pin 10 and 27
8. GDU J1012 Nav HSDB 1 Pins 3, 2, 20, 19 to GPS 175
9. GDU J1012 TX HSDB 2 Pins 5, 4, 7, 6 to GTX 345
10. GDU J1012 Tx HSDB 3 Pins 22, 21, 39, 38 to GTR 205x
11. GPS 175 Remove Connext Pins 8, 30, 51
12. GSP 175 Remove HSDB Transponder Pins 11, 33, 10, 32
13. GPS 175 Add HSDB 1 Pins 11, 33, 10, 32 to GDU
14. GPS 175 Add Serial 8, 30, 51 to transponder
15. GTX 345 Remove HSDB 1 Pins 6, 1, 7, 2
16. GTX 345 Add HSDB 1 Pins 6, 1, 7, 2 to GDU
17. GTX 345 Remove Serial 8, 30, 51 to GDU
18. GTX 345 Add Serial 8, 30, 51 to GPS 175
19. GTR 205 
20. Dad what about master caution and master warning inputs to clear either?


## Typical HSDB 4 Wire Colors
1. White/<Color> +VE (i.e. A)
2. <Color>/White -VE (i.e. B)
3. Blue is 1st, Orange is 2nd


From Manual
## Nav HSDB Interconnect
Page B-14
|-------------|--------|--------------|
| J1012       | P1751  | Color        |
|-------------|--------|--------------|
| **3**,5,22  | **11** | White/Blue   |
| **2**,4,21  | **33** | Blue/White   |
| **20**,7,39 | **10** | White/Orange |
| **19**,6,38 | **32** | Orange/White |


## Transponder HSDB Interconnect
Page B-25
|-------------|---------|--------------|
| J1012       | P3252   | Color        |
|-------------|---------|--------------|
| 3,**5**,22  | **7**,9 | White/Blue   |
| 2,**4**,21  | **2**,4 | Blue/White   |
| 20,**7**,39 | **6**,8 | White/Orange |
| 19,**6**,38 | **1**,3 | Orange/White |

## Comm HSDB Interconnect
Page B-18
|-------------|--------|--------------|
| J1012       | P1     | Color        |
|-------------|--------|--------------|
| 3,5,**22**  | **25** | White/Blue   |
| 2,4,**21**  | **24** | Blue/White   |
| 20,7,**39** | **4**  | White/Orange |
| 19,6,**38** | **3**  | Orange/White |
