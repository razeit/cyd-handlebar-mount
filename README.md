# ES3C35P display case and handlebar mount

3D printed cases for the LCDwiki / Hosyond **ES3C35P** 3.5" ESP32-S3 touchscreen with a 3000 mAh battery inside. Made for DIY go-karts and electric minibikes. Use one on its own, or slide it into a mount that clamps to a handlebar.

![Wireless version](wireless/images/views.png)

## Pick a version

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

- **Display:** LCDwiki ES3C35P only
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
