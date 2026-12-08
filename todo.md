# Rev 2 hardware changes (from rev 1 bring-up, 2026-11-22)

## Schematic
- [x] C21 (e-paper charge pump): 4.7uF **25V**, 0805 — swings ~20V, 16V 0603 fitted on rev 1
- [x] 10k pull-up on GPIO2 (R210) — doesn't select boot mode (rev 1 boots fine), but the ESP32-C3 datasheet recommends a pull-up against glitches
- [ ] J1 symbol pin names: panel is Waveshare 2.13" (G) V2 (VDD_15V on pin 18, VGP/VGN on 21/23), not SSD1680 naming
- [ ] Optional: UART0 TX/RX test pads — ~PGOOD/~CHG on GPIO20/21 stay (no free GPIOs; USB-Serial-JTAG is the console)

## PCB
- [ ] U2 (BQ24074 QFN): thermal relief / less copper so it can be reworked without 420°C for 60s (first U2 was lost/damaged in rework)
- [ ] R5/R6 placement: more clearance — they bridged on rev 1 and killed the EPD booster (GDR pulled to ~80mV)

## Enclosure (lid in `hw/enclosure/`, found while fitting the board, 2026-12-08)
- [ ] D5 (WS2812) sits under the e-paper panel and lights up through it, so the lid has no LED window. Move it outside the panel footprint (panel spans board-centre x -25.0..+34.1, y ±14.6, 8 mm above the board) or drop it
- [ ] USB-C goes through a 10 cm panel-mount extension (90° plug into J603, M2 plate on the lid wall at 16 mm below the board). The wall cutout `usbW` x `usbH` = 12.8 x 5.6 mm is a guess: measure the receptacle bezel and adjust before printing the main body
- [ ] Battery (Akyga LP103040) ships with JST SYP 2.54 mm; J2 is JST PH 2.0 mm. Re-crimp or change J2. Leads need ~60 mm: from the cell end up past the platform edge to J2 (side entry, plug comes in from the board edge at y -23)

## Open
- [ ] IC2 (VL53L4CD): ID/boot OK but first range returns raw status 1 (VCSEL continuity) and ranging stalls. Schematic and footprint checked OK — suspect pad 1/2/13 solder joint; reflow and retest before changing anything

# Notes
- U2 pin 15 is ITERM on BQ24074 (SYSOFF only on '75/'79) — floating is correct
- All ESP32-C3 GPIOs are used (GPIO8 = strap pull-up only, 18/19 = USB)
- Bring-up test firmware: `sw/hw-test` (ESP-IDF v6.1, `source ~/.espressif/tools/activate_idf_v6.1.fish`)
