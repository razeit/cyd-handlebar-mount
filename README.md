# CYD handlebar mount

3D printed cases for LCDwiki / Hosyond ESP32 touchscreens ("cheap yellow displays", or CYD) from 2.8" to 4.0", with a 3000 mAh battery inside. Made for DIY go-karts and electric minibikes. Use one on its own, or slide it into a mount that clamps to a handlebar.

![Wireless version](wireless/images/views.png)

## Find your board

| Screen | Boards | USB-C case | Wireless case |
|---|---|---|---|
| 2.8" | E32R28T, E32N28T, ES3C28P, ES3N28P | [cyd-2.8](cyd-2.8/) | [cyd-2.8-wireless](cyd-2.8-wireless/) |
| 3.2" | E32R32P, E32N32P | [cyd-3.2](cyd-3.2/) | [cyd-3.2-wireless](cyd-3.2-wireless/) |
| 3.5" ESP32 | E32R35T, E32N35T | [cyd-3.5](cyd-3.5/) | [cyd-3.5-wireless](cyd-3.5-wireless/) |
| 3.5" ESP32-S3 | ES3C35P | [screwless](screwless/) or [screws](screws/) | [wireless](wireless/) |
| 4.0" | E32R40T, E32N40T, ES3C40P | [cyd-4.0](cyd-4.0/) | [cyd-4.0-wireless](cyd-4.0-wireless/) |

Boards starting with E32 have a regular ESP32, and ES3 an ESP32-S3. Other makers' yellow boards can have different sizes, so check yours against the maker's drawing first.

The `cyd-` cases close and lock like the screwless ES3C35P version. The wireless ones add MagSafe / Qi charging, need soldering at the battery, and are heavier, so they have less margin on the mount. Every case except `screws` fits the same handlebar mount, so you can swap screens without unbolting it.

![2.8 inch](cyd-2.8/images/views.png)
![4.0 inch](cyd-4.0/images/views.png)

## ES3C35P versions

| | [Screws](screws/) | [Screwless](screwless/) | [Wireless](wireless/) |
|---|---|---|---|
| Case closes with | 4 M3 screws | Printed side keys | Printed side keys |
| Locks to the mount with | Latch and 2 M4 screws | Printed quarter-turn stud | Printed quarter-turn stud |
| Clamps to the bar with | 2 M5 screws | 4 M5 screws | 4 M5 screws |
| Charging | USB-C | USB-C | MagSafe / Qi, or USB-C |
| BOOT and RESET | Open the case | Open the case | Holes in the back |

**Screwless** is the one to start with. **Wireless** adds MagSafe charging, and needs soldering at the battery.

Each folder has its own README with the parts list, print settings, build steps and strength estimates.

## What's in each folder

- `print/`: 3MF plates for a Bambu A1, P1 or X1, with settings included
- `stl/`: one STL per part, for any printer
- `cad/`: a STEP file of the whole assembly, for editing

## Fits

- **Display:** the boards listed above
- **Battery:** 36 × 10 × 65 mm LiPo
- **Handlebar:** 22.2 mm (7/8") or 28.6 mm (1-1/8"), with a straight, clear, horizontal piece 40 mm wide for the screws version or 60 mm for the others
- **Material:** PETG or ASA, plus TPU 95A

## No firmware here

These are only the printed parts. You need your own software for the display.

## Before you use it

These designs come from CAD and simulation. Strength figures are estimates, and none of the versions has been confirmed on a real build yet. Print one and test the fit before you print more. The case is not waterproof. Lithium batteries can catch fire if they are wired backwards, damaged or overheated, so check polarity with a meter and charge where you can see it. Check the mount before each ride. Use it at your own risk.

## License

Public domain, under [CC0 1.0](LICENSE). Print it, change it, sell it, no credit needed.

**No warranty of any kind, express or implied.** Everything here is provided as is. That includes no warranty of merchantability, fitness for a particular purpose, or safety. You build and use it entirely at your own risk, and the author is not liable for any injury, fire, damage or loss that results.
