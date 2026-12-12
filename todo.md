# Rev 2 hardware changes (from rev 1 bring-up, 2026-11-22)

## Schematic
- [x] C21 (e-paper charge pump): 4.7uF **25V**, 0805 — swings ~20V, 16V 0603 fitted on rev 1
- [x] 10k pull-up on GPIO2 (R210) — doesn't select boot mode (rev 1 boots fine), but the ESP32-C3 datasheet recommends a pull-up against glitches
- [ ] J1 symbol pin names: panel is Waveshare 2.13" (G) V2 (VDD_15V on pin 18, VGP/VGN on 21/23), not SSD1680 naming
- [ ] Optional: UART0 TX/RX test pads — ~PGOOD/~CHG on GPIO20/21 stay (no free GPIOs; USB-Serial-JTAG is the console)

## PCB
- [ ] U2 (BQ24074 QFN): thermal relief / less copper so it can be reworked without 420°C for 60s (first U2 was lost/damaged in rework)
- [ ] R5/R6 placement: more clearance — they bridged on rev 1 and killed the EPD booster (GDR pulled to ~80mV)

## Enclosure (in `hw/enclosure/`; puck on a Weck RR100 plastic lid since 2026-12-11)
- [ ] D5 (WS2812) sits under the e-paper panel's edge. The bracket has a notch over it (`ledX`, `ledY`) and the cover has no window, so it only glows through the translucent cover. Moving D5 outside the panel footprint (panel spans board-centre x -25.0..+34.1, y ±14.6) would make it much brighter
- [ ] USB-C goes through a 10 cm panel-mount extension (90° plug into J603, M2 plate on the enclosure wall 13 mm below the board). The wall cutout `usbW` x `usbH` = 12.8 x 5.6 mm is a guess: measure the receptacle bezel and adjust before printing the main body
- [ ] Battery (Akyga LP103040) ships with JST SYP 2.54 mm; J2 is JST PH 2.0 mm. Re-crimp or change J2. The cell lies flat under the board, leads at the -x end. The MFS101D switch sits in the back-left wall, so run the battery + lead through it: about 50 mm cell to switch, then about 35 mm switch to J2
- [ ] Weck plastic lid dimensions in the model are estimates (`lidR` 56, `lidH` 11, `lidT` 1.5 mm): measure the real lid. Drill it using the enclosure as a template: 5 x 3.4 mm screw holes and one 16 mm sensor hole

## Open
- [ ] IC2 (VL53L4CD): ID/boot OK but first range returns raw status 1 (VCSEL continuity) and ranging stalls. Schematic and footprint checked OK — suspect pad 1/2/13 solder joint; reflow and retest before changing anything

# Notes
- U2 pin 15 is ITERM on BQ24074 (SYSOFF only on '75/'79) — floating is correct
- All ESP32-C3 GPIOs are used (GPIO8 = strap pull-up only, 18/19 = USB)
- Bring-up test firmware: `sw/hw-test` (ESP-IDF v6.1, `source ~/.espressif/tools/activate_idf_v6.1.fish`)
