# CYD 4.0" wireless charging case

Fits **E32R40T, E32N40T, ES3C40P**. For the plain USB-C version, see [cyd-4.0](../cyd-4.0/).

The 4.0" board is wider than the mount's arms, so this case steps out 3 mm a side in front of them. It is also about 10 mm taller and 4 mm deeper than the other wireless cases.

The screwless case with a Qi receiver and a MagSafe-compatible magnet ring in the back. It is meant to stick to an Apple MagSafe charger and charge there. The USB-C port is still there, behind a plug, for flashing and charging by cable. BOOT and RESET can be reached through two small slots in the back.

![Four views](images/views.png)

![Cut in half](images/cutaway.png)

**Not built yet.** Make one and prove the charging before you make a batch.

The cradle, clamp and lock stud are the same as every other screwless and wireless case here. The side keys are longer, and only swap with the plain 4.0" case.

## Read this before wiring it

- **Use the BQ51050 receiver.** The same listing sells a BQ51013B, which puts out 5 V. Connected to a battery, it could overcharge it.
- **Assume nothing stops the charge if the battery gets too hot.** How this board wires its temperature pin (TS) is not confirmed. The BQ51050B chip supports an NTC there.
- **Estimated battery temperature while charging:** 34–39 °C in a 25–30 °C room, and about 44 °C in a worse case. The usual limit is 45 °C.
- **Charge with the power button off,** and never by USB and MagSafe at once.
- **The magnets may let it slide down the charger.** Try it over something soft first.

## Wiring

```
battery + ──┬── switch ── board BAT +
            └── receiver BAT +
battery − ──┬──────────── board BAT −
            └── receiver BAT −
```

The receiver sits across the battery, on the battery side of the switch and after the battery's own protection circuit. Its charge current is 314 / R amps: 510 Ω as sold gives about 0.6 A by that formula, though the seller lists it as 1 A.

## Fit limits

| Part | Room in the case |
|---|---|
| Coil | 40 × 28 mm, up to 1.1 mm thick |
| Receiver board | 31 × 24 mm, up to 2.4 mm tall with its parts |
| Magnet ring | 54 × 46 × 1.5 mm |
| BOOT and RESET slots | 2.4 mm wide, about 26 mm deep. They are slots because the two boards have their buttons in slightly different places |

## Printing

**Bambu A1, P1 or X1:** open the 3MF files in `print/`. The parts are laid out and carry their wall and infill settings.

**Any other printer:** use the files in `stl/`, one per part, in mm. An STL carries no settings, so use this table. The STEP file in `cad/` is the whole assembly, for changing the design.

| STL | Print | Material | Walls | Infill |
|---|---|---|---|---|
| `case_front.stl` | 1 | PETG or ASA | 4 | 30% |
| `case_back.stl` | 1 | PETG or ASA | 4 | 100% |
| `battery_cover.stl` | 1 | PETG or ASA | 3 | 100% |
| `battery_tray.stl` | 1 | PETG or ASA | 3 | 100% |
| `cradle.stl` | 1 | PETG or ASA | 6 | 100% |
| `saddle.stl` | 1 | PETG or ASA | 6 | 100% |
| `bar_cap.stl` | 1 | PETG or ASA | 6 | 100% |
| `side_key_x2.stl` | 2 | PETG or ASA | 4 | 100% |
| `lock_stud.stl` | 1 | PETG or ASA | 6 | 100% |
| `sleeve_x2_tpu.stl` | 2 | TPU 95A | 4 | 100% |
| `switch_boot_tpu.stl` | 1 | TPU 95A | 3 | 100% |
| `usb_plug_tpu.stl` | 1 | TPU 95A | 3 | 100% |
| One gasket, see below | 1 | TPU 95A | 2 | 100% |
| `battery_bumper_tpu.stl` | 1 | TPU 95A | 2 | 100% |
| `battery_pad_tpu.stl` | 1 | TPU 95A | 2 | 100% |
| `corner_spring_x4_tpu.stl` | 4 | TPU 95A | 2 | 100% |
| `lock_spring_tpu.stl` | 1 | TPU 95A | 2 | 100% |
| `rail_pad_right_tpu.stl` | 1 | TPU 95A | 3 | 100% |
| `rail_pad_left_tpu.stl` | 1 | TPU 95A | 3 | 100% |

### Pick one gasket

| STL | For |
|---|---|
| `gasket_touch_tpu.stl` | E32R40T (touch) |
| `gasket_no_touch_tpu.stl` | E32N40T (no touch) |
| `gasket_s3_tpu.stl` | ES3C40P (S3, touch) |

The TPU plate has `gasket_touch_tpu`. For any other board, print its gasket from the STL.

The maker's documents disagree on how thick the ES3C40P is (10.8 or 11.45 mm in total), so try the front, gasket and board together before you close the case.

### Notes

- Not PLA. It softens in a hot car or strong sun.
- Feed TPU from an outside spool holder, not a multi-material unit.
- For a 22.2 mm (7/8") bar, use the two `sleeve_x2_tpu` halves. For a 28.6 mm (1-1/8") bar, print two of `sleeve_28.6_bar_x2_tpu.stl` or `print/sleeve-for-28.6-bar-print-two.3mf` instead, with the same settings.
- To use the case without a handlebar mount, skip `cradle`, `saddle`, `bar_cap`, the sleeves, `lock_stud`, `lock_spring_tpu` and the rail pads.

## Parts to buy

| Part | Qty | Notes |
|---|---|---|
| LCDwiki / Hosyond 4.0" ESP32 (E32R40T, E32N40T) or ESP32-S3 (ES3C40P) display | 1 | Check the model number on the listing |
| 3.7 V LiPo pouch, 3000 mAh, 36 × 10 × 65 mm | 1 | With protection circuit and JST 1.25 mm 2-pin plug. Check polarity: it is not standard |
| 1208YD latching push button, 12 × 8 × 8 mm | 1 | 30 V 1 A, 2 contacts |
| [ElectroDragon Qi receiver, **BQ51050** option](https://www.electrodragon.com/product/wireless-charge-receiver-board-qi/) | 1 | 31 × 24 mm board with coil, charges a 4.2 V LiPo directly |
| [Magnet ring for MagSafe, 54 × 46 × 1.5 mm, N52](https://totalelement.com/products/54-x-46-x-1-5mm-magsafe-neodymium-rare-earth-magnet-phone-attachment-ring-assembly-with-alignment-magnet-5-pack) | 1 | Phone-case side. Check that it snaps onto your charger before gluing |
| Flexible ferrite sheet, self-adhesive, 0.3–0.6 mm | 1 | Cut to a 44 mm disc |
| 26 AWG silicone wire, red and black | – | About 180 mm of each |
| Double-sided thermal tape, 0.2 mm | – |  |
| Two-part epoxy | – | Holds the ring |
| M5 × 90 mm socket head screw (ISO 4762), stainless | 4 | Handlebar mount only |
| M5 nylon lock nut (DIN 985) | 4 | Handlebar mount only |
| M5 wide washer, 15 mm OD (ISO 7093) | 8 | Handlebar mount only |
| JST 1.25 mm 2-pin extension lead, 100–150 mm | 1 | One plug, one socket. The switch goes in its red wire |
| Heat-shrink, 2 mm and 5 mm | – |  |
| Rosin-core solder, Kapton or electrical tape | – |  |

## Tools

- 4 mm hex key (M5 screws)
- Torque driver reading 1 to 5 N·m, with a 4 mm hex bit
- 8 mm wrench (M5 nuts)
- Multimeter
- USB-C cable
- Soldering iron
- Wire cutters and strippers
- 1.5 mm hex key or driver, 30 mm or more of bare shaft (BOOT and RESET)
- MagSafe charger
- Caliper

## Strength estimates

These come from computer simulation, not from tested parts. The board's weight is a guess. Good layer bonding matters: a poor print can be far weaker.

| Check | Result | Target |  |
|---|---|---|---|
| Rough ride, 60 °C | 2.01 | 3 | **Falls short** |
| One upper screw missing | 1.85 | 3 | **Falls short** |
| Lock holds, 88 N | 2.42 | 3 | **Falls short** |
| Dropped case, 588 N | 1.43 | 1.5 | **Falls just short.** 0.48 with a poor print |
| Thumb press on the back, 50 N | 2.28 | 2 | Pass |
| Dropped on its back, 588 N | 2.13 | 1.5 | Pass, but 0.89 with a poor print |
| Test crash, 248 N | 3.03 | 1.5 | Pass |

**This is the heaviest case here, and has the least margin on the mount.** Ride gently with it, or use the plain [cyd-4.0](../cyd-4.0/).

This case is heavier than the screwless one on the same mount, so the mount has less margin. A 3 means it is estimated to take three times the expected load.

## Build steps

### 1. Try the printed fits first

- Do this with everything empty, before any electronics.
- Put the two case halves together and slide a key down each side slot from the top, until its tab clicks. It should take a light push.
- To take a key out, lift the tip of its tab with a fingernail and slide it up.
- Slide the empty case down into the cradle and lift it out again.
- Too tight? Clear any strings, then open that part's STEP file, add 0.1 mm of clearance, and reprint only that part.

### 2. Try the switch in its pocket

- Drop the switch, button up, into the pocket at the top of the case front. Hold the back against it: the halves should still close, and the button should move freely.
- Too tight or loose? Adjust the pocket in the STEP file and reprint both halves.

### 3. Check the charging parts

- The receiver must be the BQ51050 version, for a 4.2 V battery. The same listing sells a BQ51013B: that one puts out 5 V, and must never be joined to a battery.
- Check every one before you solder it. Read the marking on its largest chip with a magnifier or phone camera: use only BQ51050B. Then hold the receiver alone on the charger and measure its battery + and −. Reject it if it ever reads above 4.25 V. A low or jumpy reading with no battery proves nothing.
- Measure them: coil up to 1.1 mm thick, receiver board up to 2 mm with its parts.
- Hold the magnet ring to your MagSafe charger. One face snaps on and centers itself, the other pushes away or sits off center. Mark the face that snaps on. If neither does, it's the wrong ring.

### 4. Wire the switch and receiver into the lead

- Use the extension lead, with no battery near it.
- Cut its red wire near the battery end. Trim the switch's contacts to about 4 mm, slide on heat-shrink, and solder a red end to each.
- Cut one red and one black wire about 180 mm long for the receiver. Solder the red one to the switch contact on the battery's side, together with that red wire.
- Bare 5 mm of the lead's black wire and solder the receiver's black wire to it.
- Cover every joint with heat-shrink, so no bare metal shows. Leave the far ends of the receiver's wires loose and taped apart until the next step.

### 5. Check + and − with a meter

- A battery wired backwards can destroy the boards or start a fire. Plugs that fit are often wired the other way.
- Find + and − printed beside the board's BAT socket. Plug the battery into the lead, and hold the other plug to BAT without pushing it in.
- Red probe on the contact that would meet +, black on the other: about +3.7 V with the switch on, 0 V when off.
- Now the two loose receiver wires: about +3.7 V, red to +, with the switch on or off.
- A minus sign means it's backwards: don't use it. Unplug the battery, then solder those wires to the receiver's battery + and −, whether that's pads or the short wires it came with, and cover them.

### 6. Test the charging on the bench

- Do this before you glue anything. Always connect the battery before the charger.
- Tape the coil to the inside of the empty back, and plug the battery into the lead. Leave the switch off.
- Hold the back on your MagSafe charger. The receiver's light should come on.
- Watch it for 10 minutes, with the meter on the battery's + and −. Stop if it goes above 4.25 V, if the battery gets warm, or if anything is too hot to touch or smells. Take it off the charger, then unplug the battery.

### 7. Load the software and memory card

- The card slot can't be reached once the case is closed.
- Power the board by USB-C, with no battery yet, and check the screen and touch.
- Put in a microSD card if you use one.
- Unplug the USB cable.

### 8. Lay the gasket in the front

- Lay the front face down on a soft cloth.
- Put the TPU gasket for your board in the shallow groove round the window, flat side down and thin lip up.

### 9. Lay the board in the front

- Peel off the screen film.
- Lower the board in glass down, with its USB-C socket at the case's opening. Its four corner holes go over the four pins.
- It rests on the corner posts, and the gasket's lip just touches the glass.

### 10. Drop in the switch and its boot

- Set the boot over the button, then lower both together, button toward the top of the case.
- The boot's rim goes in the groove, and the two contacts in the slots at the switch's ends.
- Tuck the right-hand wire back under the switch, through the channel.

### 11. Plug the lead into the board

- Only if the polarity check passed, and with the battery still unplugged.
- Push the plug into BAT by its housing, not by the wires.
- Run the lead up the back of the board and tape it flat to the board, so it can't rub on the solder joints.

### 12. Put the battery cover over the board

- Rings down, one over each pin. The lead comes out past its top edge.
- Never leave this cover out: it is meant to keep the board's sharp solder joints off the battery.

### 13. Glue in the ring and coil

- Lay the back half open side up.
- Put a thin line of epoxy in the round groove and press the ring in, marked face down. Let it cure.
- Tape the coil in its pocket and the ferrite sheet over it. The ferrite goes on the battery's side of the coil, never on the charger's.
- Tape the receiver below, parts up, with Kapton between it and the ring. Wrap Kapton over its lower edge too, since the hex key passes close to it. Keep all wires clear of the two small slots.

### 14. Fit the battery tray and soft parts

- Lower the battery tray onto its four posts. It keeps an air gap between the battery and the coil, so never leave it out.
- Push a small TPU spring ring onto each of the four corner pegs, flat side down.
- Stand the zigzag battery bumper in the tray, its open end at the notch at the top.

### 15. Lay the battery in its tray

- Use a 4.2 V battery with its own protection circuit, whose maker allows charging at 1 A or more. Don't use a dented, swollen or punctured battery.
- Lead toward the top, out through the notch. The zigzag wall should touch it lightly on all sides: never force, fold or crease it.
- Then lay the zigzag pad on top of it.
- This tray is for a 36 x 10 x 65 mm battery. A smaller one will slide about.

### 16. Connect it and test again

- Switch off. Plug the battery into the lead.
- Press the switch: the screen should light. If anything gets hot or smells, unplug it at once.
- Switch off again, and tuck the joined plugs into the empty space at the top left.
- Rest the open case on the MagSafe charger once more, switch off. Close it only if the receiver's light comes on.

### 17. Lower the back over the front

- Keep the wires off the four corner springs, and out of the seam and the side slots.
- The halves should nearly meet under light finger pressure, with only the soft springs pushing back. If something hard stops them, lift off and move the wires. Never squeeze it shut.
- Don't glue or seal the seam: gas from a failed battery needs a way out.

### 18. Slide in the two side keys

- Hold the halves together and slide a key down each side slot, smooth side out, until its tab clicks.
- Both tabs must have clicked and lie flat. Try to pull the halves apart and to push each key up: nothing should move.
- To open the case again, lift each tab's tip with a fingernail and slide the key up and out.

### 19. Fit the USB plug

- Push the small round knob on its tail into the hole beside the USB opening. It stays there for good.
- Press the plug into the opening until its rim is flat all round.
- Pull it out by the tab to charge, and always put it back.

### 20. Press the pads onto the cradle

- Press a TPU pad onto the top of each cradle arm, peg first, with its narrow tongue toward the middle.

### 21. Put the sleeve on the bar

- Use the thick halves on a 22.2 mm bar, or the thin ones from `sleeve-for-28.6-bar-print-two.3mf` on a 28.6 mm bar. Never clamp without a sleeve.
- Pick a straight, round part of the bar, clear of cables, and wipe off all oil.
- If the bar has no such spot 60 mm wide, the clamp won't hold there.

### 22. Put the screws through the cradle

- A wide washer goes under each of the four M5 screw heads, down in its round pocket on the side facing you. The heads end up under the case.
- Push the saddle onto the screws from behind, hollow side away from the cradle.

### 23. Clamp it to the bar

- Hold the saddle against the sleeve, open end of the rails up, and put the cap on from behind.
- Add a wide washer and a lock nut to each screw. The nut's plastic ring faces away from the clamp.
- Tip the cradle to face you. Upright, the case stands about 100 mm above the middle of the bar. Take it off for jumps, racing or hard riding if it stands above your bar pad.
- The nuts are stiff to turn even when loose. Measure that drag with the torque driver, then tighten all four in small steps, corner to corner, to 1.5 N·m above it. Never more: overtightening can crack the clamp.
- The cradle should not turn on the bar by hand. Leave an even gap above and below the bar. If a gap closes up, the sleeve is wrong for the bar.
- This case is heavier than the plain one, and the cradle fell short of its strength target in the rough ride test. So check the cradle's arms for cracks or white marks before every ride, and take the case off for jumps or hard riding.
- Ride only with all four screws tight. Don't use a clamp part that has cracked or turned white: reprint it.

### 24. Slide the case in and lock it

- Slide the case down until it sits on the two pads.
- Put the big TPU ring on the lock stud, flat side toward the cradle.
- Press down on the case and push the stud into the hole from behind, with its handle level. Turn the handle upright and let go. It should spring back about 1 mm and refuse to turn.
- If it won't go in, the case isn't fully down.
- To take the case off, push the stud in, turn its handle level, pull it out and lift the case.
- Turn the bars from side to side. Nothing should touch the case or pull on a cable. At both ends, check that the throttle snaps shut and that the brakes and clutch work fully.
- Never ride with a USB cable plugged in.
- Before every ride, check the lock and both key tabs, and try to turn the clamp on the bar.
- Tighten all four M5 nuts again, to the same torque, after a day, after the first ride and after the first hot day, then once a month. Plastic slowly gives under the washers. The case has to come out to reach the screw heads.

### 25. Charge it on MagSafe

- Lithium batteries can catch fire if they are damaged or overheated. Charge on a hard surface, away from anything that burns, where you can see it.
- Take the case off the bike and wipe any metal grit off its back. Switch it off, then set it on the charger, screen upright. With the switch on, charging may never finish. Expect 5 to 7 hours from empty.
- Let go slowly the first time, over something soft, and check that it doesn't slip or tip.
- Assume that nothing stops the charge if the battery is too hot or freezing. Charge only between about 5 and 25 °C, never straight after riding in the sun. On the first full charge, feel the case every half hour, and stop if it's uncomfortably warm.
- Use one charger at a time: never USB and MagSafe together.
- The magnets can affect pacemakers and similar implants, and wipe bank cards. Keep them away.

### 26. Charge or flash it by USB

- Take it off the bike and pull the USB plug out by its tab. Try your cable: it must go fully in. Put the plug back after.
- To charge by USB, leave the switch on. Expect 10 hours or more.
- Flashing works with the switch on or off. If it won't start, hold BOOT, tap RESET, then let go of BOOT. They are behind the two small slots in the back: seen from behind, BOOT is on the right.
- Poke the 1.5 mm hex key straight in, about 26 mm, and press gently until it clicks. Don't tilt it: the charging board is just above, and is always connected to the battery.
- If water gets in, don't charge it: open it, unplug the battery and let it dry. The case isn't waterproof.
- After a hard crash, open it. Stop using a dented or swollen battery, and reprint any cracked part.
