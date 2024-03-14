In Persona 4 Arena Ultimax's Steam release, the game's training mode recordings are stored in within the **save.dat file**, found within the 'User/Appdata/Roaming/P4U2/Save' folder. If you were to open the file in a Hex Editor, you'll be able to find that the **training mode recordings begin** at Offset(h): **C5D28** and traditionally would end at Offset(h): **CCC78**. This spacing has **5 recordings** stored within them with a **default length of 2400 frames**(about 40 seconds) for each recording. Inside of the recording structure, there is set length to read from and so the recording doesn't halt with no inputs for the default length. Additionally, the distance from these two offset points can vary when a recordings goes beyond the default length. 

When looking at the hexadecimal values, the recording starts **14 units** after the **initial Offset(h): C5D28** at Offset(h): **C5D3C**. From there, you'll be able to identify that each frame of a recording has a hex value and is followed by an empty value of 00. For example, a **full frame** would look like this '**05 00**'. The first value, **05**, corresponds to the **attack input pressed by the player and direction on their controller**. While the second value, **00**, is typically an **empty value to allow easy readability**. The game's directional controller inputs follows the same numpad notation seen by many other games and is rather self explanatory. While, attack inputs are given a value from the type of button it is.

## Hexadecimal Identifiers used in P4U2's Save File
0 is a placeholder for where an attack or directional input would be.
| Controller Direction | Hexadecimal Value |
| ------------- | ------------- |
| Up Right | 09 |
| Up | 08 |
| Up Left | 07 |
| Right | 06 |
| Neutral | 05 |
| Left | 04 |
| Down Right | 03 |
| Down | 02 |
| Down Left | 01 |

| Attack ID | Hexadecimal Value |
| ------------- | ------------- |
| A | 10 |
| B | 20 |
| C | 40 |
| D | 80 |
| AB - All Out Attack | 30 |
| AC - Evasive Action | 50 |
| BC - Unused? | 60 |
| AD - Unused? | 90 |
| BD - Reversal | A0 |
| CD - Throw | C0 |
| ABC - One More Cancel | 70 |
| ABD - Unused? | B0 |
| ACD - Burst | D0 |
| BCD - Unused? | E0 |
| ABCD - One More Cancel | F0 |
| " " - Empty Input | 00 |

![image](https://user-images.githubusercontent.com/99434390/215360627-1cc492e4-750c-424d-9098-42c197408168.png)
