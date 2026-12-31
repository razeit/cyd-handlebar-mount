# Case with screws

The first version. The case is held shut by four M3 screws, and slides into a handlebar cradle with a latch and two M4 lock screws. Charges by USB-C.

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
| `sleeve_x2.stl` | 2 | PETG or ASA | 4 | 100% |
| `switch_boot_tpu.stl` | 1 | TPU 95A | 3 | 100% |
| `usb_plug_tpu.stl` | 1 | TPU 95A | 3 | 100% |

- Not PLA. It softens in a hot car or strong sun.
- Feed TPU from an outside spool holder, not a multi-material unit.
- Use the two `sleeve_x2` halves for a 22.2 mm (7/8") bar.
- To use the case without a handlebar mount, skip `cradle`, `saddle`, `bar_cap` and the sleeves.

## Parts to buy

| Part | Qty | Notes |
|---|---|---|
| LCDwiki ES3C35P 3.5" ESP32-S3 display | 1 | Also sold under the Hosyond name |
| 3.7 V LiPo pouch, 3000 mAh, 36 × 10 × 65 mm | 1 | With protection circuit and JST 1.25 mm 2-pin plug. Check polarity: it is not standard |
| 1208YD latching push button, 12 × 8 × 8 mm | 1 | 30 V 1 A, 2 contacts |
| M3 × 25 mm button head screw (ISO 7380-1) | 4 | Closes the case |
| M3 nylon lock nut (DIN 985) | 4 | Closes the case |
| Soft open-cell sponge foam, 3 mm, self-adhesive | 1 | Strips around the battery |
| Soft closed-cell foam sheet, 1 mm, self-adhesive, 56 × 85 mm | 1 | Screen gasket |
| M5 × 50 mm button head screw (ISO 7380-1) | 2 | Handlebar mount only |
| M5 nylon lock nut (DIN 985) | 2 | Handlebar mount only |
| M5 wide washer, 15 mm OD (ISO 7093) | 4 | Handlebar mount only |
| M4 × 12 mm socket head screw (ISO 4762) | 2 | Handlebar mount only |
| M4 nylon lock nut (DIN 985) | 2 | Handlebar mount only |
| JST 1.25 mm 2-pin extension lead, 100–150 mm | 1 | One plug, one socket. The switch goes in its red wire |
| Heat-shrink, 2 mm and 5 mm | – |  |
| Rosin-core solder, Kapton or electrical tape | – |  |

## Tools

- 2 mm hex key (M3 screws)
- 3 mm hex key (M5 and M4 screws)
- 8 mm wrench (M5 nuts)
- Multimeter
- Masking tape
- Scissors
- USB-C cable
- Soldering iron
- Wire cutters and strippers

## Strength estimates

These come from computer simulation, not from tested parts. Good layer bonding matters: a poor print can be far weaker.

| Check | Result | Target |  |
|---|---|---|---|
| Test crash, 226 N | 1.55 | 1.5 | Pass |
| Clamp, 1500 N per screw | 1.7 | 1.5 | Pass |
| Latch hold | 2.57 | 2 | Pass |
| Rough ride, 60 °C | 3.15 | 3 | Pass |

Poor prints fail the first three. The mount was never checked for slow creep in long heat, and is probably weak there. The screwless version's mount was.

## Build steps

### 1. Try the empty case in the rails

- Clear any strings from the grooves and rails.
- Slide the empty case back down into the cradle until the latch clicks.
- Pinch the orange tab back against the stop behind it, and slide the case out again.
- Too tight? Open the cradle's grooves by 0.1 mm in the STEP file and reprint it.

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

### 6. Stick the gasket in the front

- Lay the front face down on a soft cloth.
- Cut the foam sheet to 56 × 85 mm, with a 50.6 × 75 mm hole that is 2.6 mm nearer the top than the middle.
- Stick it round the window, clear of the opening.

### 7. Lay the board in the front

- Peel off the screen film.
- Lower the board in glass down, with its USB-C socket at the case's opening.
- It rests on the four corner posts, and the foam just touches the glass.

### 8. Drop in the switch and its boot

- Set the boot over the button, then lower both together, button toward the top of the case.
- The boot's rim goes in the groove, and the two contacts in the slots at the switch's ends.
- Tuck the right-hand wire back under the switch, through the channel.

### 9. Plug the lead into the board

- Only if the polarity check passed, and with the battery still unplugged.
- Push the plug into BAT by its housing, not by the wires. It goes in from the middle of the board.
- Run the lead up the back of the board and tape it flat, so it can't rub on the solder joints.

### 10. Put the battery cover over the board

- Rings down, one on each screw hole. The lead comes out past its top edge.
- Stick the two long foam strips on the cover, soft sponge only.
- Never leave this cover out: it is meant to keep the board's sharp solder joints off the battery.

### 11. Line the battery bay with foam

- Lay the back half beside the front, open side up.
- Stick 3 mm foam on the four walls of the bay. Keep it off the notch at the top.

### 12. Lay the battery in its bay

- Don't use a dented, swollen or punctured battery.
- Lead toward the top, out through the notch. Let the foam hold it: never force, fold or crease it.
- A smaller battery needs more foam round it, until it can't slide. Don't squeeze it.

### 13. Connect the battery

- Switch off. Plug the battery into the lead.
- Press the switch: the screen should light. If anything gets hot or smells, unplug it at once.
- Switch off again, and tuck the joined plugs into the empty space at the top left.

### 14. Lower the back over the front

- Keep the wires off the four corner columns and out of the seam.
- The halves should meet by hand all the way round, closing on the boot's rim. If not, lift off and move the wires. Never squeeze it shut.

### 15. Drop in the four M3 lock nuts

- They sit in the six-sided pockets, plastic ring facing up.
- Hold them in with masking tape, then turn the case over in one piece.

### 16. Screw the case together

- Four M3 screws, from the screen side, with the 2 mm key. The lock nuts make them stiff to turn.
- Turn each a little at a time, corner to corner, and stop when snug. Overtightening cracks the print.
- Peel off the tape.

### 17. Fit the USB plug

- Push the small round knob on its tail into the hole beside the USB opening. It stays there for good.
- Press the plug into the opening until its rim is flat all round.
- Pull it out by the tab to charge, and always put it back.

### 18. Put the sleeve on a 22.2 mm bar

- Leave the sleeve out on a 28.6 mm bar.
- Pick a straight, round part of the bar, clear of cables, and wipe it clean.
- If the bar has no such spot 40 mm wide, the clamp won't hold there.

### 19. Put the screws through the cradle

- A wide washer goes under each M5 screw head, down in its round pocket.
- Push the saddle onto the screws from behind, hollow side away from the cradle.
- Press an M4 lock nut into each six-sided pocket, plastic ring toward the case.

### 20. Clamp it to the bar

- Hold the saddle against the bar, open end of the rails up, and put the cap on from behind.
- Add a wide washer and a lock nut to each screw.
- Keep the case low, not above the bar pad. Tip the cradle to face you, then tighten both a little at a time with the 3 mm key and the 8 mm wrench.
- Stop once it no longer turns by hand. Leave an even gap above and below the bar.

### 21. Slide the case in and lock it

- Push it down until the latch clicks.
- From behind, wind in both M4 screws with the 3 mm key until their heads touch. The latch alone is only for parking: don't ride without them.
- Turn the bars from side to side. Nothing should touch the case or pull on a cable. At both ends, check that the throttle snaps shut and that the brakes and clutch work fully.
- Never ride with a USB cable plugged in.
- To take it out, back out both M4 screws, pinch the tab back and lift.
- Check every screw after the first ride, after the first hot day, and now and then after.

### 22. Charge it off the bike, where you can see it

- Lithium batteries can catch fire if they are damaged or overheated.
- Charge through USB-C on a hard surface, away from anything that burns. Leave the switch on: with it off, USB runs the screen but the battery doesn't charge. From empty, expect 10 hours or more.
- Charge only between about 5 and 40 °C, never when it's freezing or hot from the sun.
- If water gets in, don't charge it. Open it, unplug the battery and let it dry. Replace the battery if it got wet.
- Don't leave the case in strong sun or a hot car, and take it off to wash the bike: the plug, boot and gasket only keep off splashes.
- After a hard crash, open it. Stop using a dented or swollen battery.
