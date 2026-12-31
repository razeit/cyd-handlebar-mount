# CYD 4.0" case

Fits **E32R40T, E32N40T, ES3C40P**.

The 4.0" board is wider than the mount's arms, so this case steps out 3 mm a side in front of them. It is also 10 mm taller and about 4 mm deeper than the others.

No hardware in the case: the halves are locked together by two printed side keys, and it locks into the cradle with a quarter-turn printed stud. Only the clamp on the bar uses screws. Charges by USB-C.

![Four views](images/views.png)

## Printing

**Bambu A1, P1 or X1:** open the 3MF files in `print/`. The parts are laid out and carry their wall and infill settings.

**Any other printer:** use the files in `stl/`, one per part, in mm. An STL carries no settings, so use this table. The STEP file in `cad/` is the whole assembly, for changing the design.

| STL | Print | Material | Walls | Infill |
|---|---|---|---|---|
| `case_front.stl` | 1 | PETG or ASA | 4 | 30% |
| `case_back.stl` | 1 | PETG or ASA | 4 | 30% |
| `battery_cover.stl` | 1 | PETG or ASA | 3 | 100% |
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

## Strength estimates

These come from computer simulation, not from tested parts. The board's weight is a guess. Good layer bonding matters: a poor print can be far weaker.

| Check | Result | Target |  |
|---|---|---|---|
| Rough ride, 60 °C | 2.51 | 3 | **Falls short** |
| One upper screw missing | 2.32 | 3 | **Falls short** |
| Lock holds, 65 N | 3.28 | 3 | Pass |
| Test crash, 248 N | 3.03 | 1.5 | Pass |
| Dropped case, 470 N | 1.80 | 1.5 | Pass, but 0.60 with a poor print |
| Clamp cap in long heat | 1.52 | 1.5 | Pass, barely |
| Clamp saddle in long heat | 1.64 | 1.5 | Pass |
| Only one clamp screw left | 0.66 | 3 | **Fail.** Never ride on one screw |
| Cap on one screw | 1.35 | 3 | **Fail** |

This case is heavier than the others on the same mount, so the mount has less margin. A 3 means it is estimated to take three times the expected load. Look for cracks or white marks on the cradle's arms before each ride.

A 150 N hit near the top of the case can turn the clamp on the bar.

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

### 3. Wire the switch into the lead

- Use the extension lead, with no battery anywhere near it.
- Cut only its red wire, near the battery end. Leave the black one whole.
- Trim the switch's two flat contacts to about 4 mm. Slide heat-shrink on, then solder one red end to each contact.
- Cover each contact completely, so no bare metal shows. Sleeve the rest of the lead too.

### 4. Check which way round the battery is wired

- A battery wired backwards can destroy the board or start a fire. Plugs that fit are often wired the other way.
- Find + and − printed on the board beside the BAT socket.
- Plug the battery into the finished lead. Hold the lead's other plug to BAT without pushing it in, and note which contact would meet +.
- Touch the multimeter's red probe to that contact and the black one to the other. Don't let the probes touch.
- Press the switch. It should show about +3.7 V when on and 0 V when off. If it shows a minus sign, don't use it: get a lead or battery wired the other way.
- Unplug the battery again.

### 5. Load the software and memory card

- Do this before you close the case. The card slot and the BOOT and RESET buttons are inside.
- Power the board by USB-C, with no battery yet, and check the screen and touch.
- Put in a microSD card if you use one.
- Unplug the USB cable.

### 6. Lay the gasket in the front

- Lay the front face down on a soft cloth.
- Put the TPU gasket for your board in the shallow groove round the window, flat side down and thin lip up.

### 7. Lay the board in the front

- Peel off the screen film.
- Lower the board in glass down, with its USB-C socket at the case's opening. Its four corner holes go over the four pins.
- It rests on the corner posts, and the gasket's lip just touches the glass.

### 8. Drop in the switch and its boot

- Set the boot over the button, then lower both together, button toward the top of the case.
- The boot's rim goes in the groove, and the two contacts in the slots at the switch's ends.
- Tuck the right-hand wire back under the switch, through the channel.

### 9. Plug the lead into the board

- Only if the polarity check passed, and with the battery still unplugged.
- Push the plug into BAT by its housing, not by the wires.
- Run the lead up the back of the board and tape it flat to the board, so it can't rub on the solder joints.

### 10. Put the battery cover over the board

- Rings down, one over each pin. The lead comes out past its top edge.
- Never leave this cover out: it is meant to keep the board's sharp solder joints off the battery.

### 11. Fit the soft parts in the back

- Lay the back half beside the front, open side up.
- Push a small TPU spring ring onto each of the four corner pegs, flat side down.
- Stand the zigzag battery bumper in the bay, its open end at the notch at the top.

### 12. Lay the battery in its bay

- Don't use a dented, swollen or punctured battery.
- Lead toward the top, out through the notch. The zigzag wall should touch it lightly on all sides: never force, fold or crease it.
- Then lay the zigzag pad on top of it.
- This bay is for a 36 x 10 x 65 mm battery. A smaller one will slide about.

### 13. Connect the battery

- Switch off. Plug the battery into the lead.
- Press the switch: the screen should light. If anything gets hot or smells, unplug it at once.
- Switch off again, and tuck the joined plugs into the empty space at the top left.

### 14. Lower the back over the front

- Keep the wires off the four corner springs, and out of the seam and the side slots.
- The halves should nearly meet under light finger pressure, with only the soft springs pushing back. If something hard stops them, lift off and move the wires. Never squeeze it shut.

### 15. Slide in the two side keys

- Hold the halves together and slide a key down each side slot, smooth side out, until its tab clicks.
- Both tabs must have clicked and lie flat. Try to pull the halves apart and to push each key up: nothing should move.
- To open the case again, lift each tab's tip with a fingernail and slide the key up and out.

### 16. Fit the USB plug

- Push the small round knob on its tail into the hole beside the USB opening. It stays there for good.
- Press the plug into the opening until its rim is flat all round.
- Pull it out by the tab to charge, and always put it back.

### 17. Press the pads onto the cradle

- Press a TPU pad onto the top of each cradle arm, peg first, with its narrow tongue toward the middle.

### 18. Put the sleeve on the bar

- Use the thick halves on a 22.2 mm bar, or the thin ones from `sleeve-for-28.6-bar-print-two.3mf` on a 28.6 mm bar. Never clamp without a sleeve.
- Pick a straight, round part of the bar, clear of cables, and wipe off all oil.
- If the bar has no such spot 60 mm wide, the clamp won't hold there.

### 19. Put the screws through the cradle

- A wide washer goes under each of the four M5 screw heads, down in its round pocket on the side facing you. The heads end up under the case.
- Push the saddle onto the screws from behind, hollow side away from the cradle.

### 20. Clamp it to the bar

- Hold the saddle against the sleeve, open end of the rails up, and put the cap on from behind.
- Add a wide washer and a lock nut to each screw. The nut's plastic ring faces away from the clamp.
- Tip the cradle to face you. Upright, the case stands about 100 mm above the middle of the bar. Take it off for jumps, racing or hard riding if it stands above your bar pad.
- The nuts are stiff to turn even when loose. Measure that drag with the torque driver, then tighten all four in small steps, corner to corner, to 1.5 N·m above it. Never more: overtightening can crack the clamp.
- The cradle should not turn on the bar by hand. Leave an even gap above and below the bar. If a gap closes up, the sleeve is wrong for the bar.
- Ride only with all four screws tight. Don't use a clamp part that has cracked or turned white: reprint it.

### 21. Slide the case in and lock it

- Slide the case down until it sits on the two pads.
- Put the big TPU ring on the lock stud, flat side toward the cradle.
- Press down on the case and push the stud into the hole from behind, with its handle level. Turn the handle upright and let go. It should spring back about 1 mm and refuse to turn.
- If it won't go in, the case isn't fully down.
- To take the case off, push the stud in, turn its handle level, pull it out and lift the case.
- Turn the bars from side to side. Nothing should touch the case or pull on a cable. At both ends, check that the throttle snaps shut and that the brakes and clutch work fully.
- Never ride with a USB cable plugged in.
- Before every ride, check the lock and both key tabs, and try to turn the clamp on the bar.
- Tighten all four M5 nuts again, to the same torque, after a day, after the first ride and after the first hot day, then once a month. Plastic slowly gives under the washers. The case has to come out to reach the screw heads.

### 22. Charge it off the bike, where you can see it

- Lithium batteries can catch fire if they are damaged or overheated.
- Charge through USB-C on a hard surface, away from anything that burns. Leave the switch on: with it off, USB runs the screen but the battery doesn't charge. From empty, expect 10 hours or more.
- Charge only between about 5 and 40 °C, never when it's freezing or hot from the sun.
- If water gets in, don't charge it. Open it, unplug the battery and let it dry. Replace the battery if it got wet.
- Don't leave the case in strong sun or a hot car, and take it off to wash the bike: the plug, boot and gasket only keep off splashes.
- After a hard crash, open it. Stop using a dented or swollen battery, and reprint any cracked or whitened part.
