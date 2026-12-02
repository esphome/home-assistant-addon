## 2026.11.2

[**Read release announcement**](https://beta.esphome.io/changelog/2026.11.0)

- [sendspin] Default static_delay_adjustable to true [esphome#22872](https://github.com/esphome/esphome/pull/22872) by [@kahrendt](https://github.com/kahrendt) (breaking-change)
- [epaper_spi] Wait for Spectra E6 to come out of reset before init [esphome#23294](https://github.com/esphome/esphome/pull/23294) by [@swoboda1337](https://github.com/swoboda1337)
- [lvgl] Fix compile error when an encoder uses only buttons [esphome#23319](https://github.com/esphome/esphome/pull/23319) by [@bdm310](https://github.com/bdm310)
- [modem] Power the SIM up with CFUN=1 when it stays unready at CFUN=4 [esphome#23163](https://github.com/esphome/esphome/pull/23163) by [@raetha](https://github.com/raetha)
- [esp32_camera_web_server] Fix abort on reboot when camera setup failed [esphome#23342](https://github.com/esphome/esphome/pull/23342) by [@swoboda1337](https://github.com/swoboda1337)
- [rx8130] Do not read the time after the RTC lost it [esphome#23365](https://github.com/esphome/esphome/pull/23365) by [@clydebarrow](https://github.com/clydebarrow)
- [async_tcp] Bump RPAsyncTCP to 1.3.2-esphome.2 [esphome#23377](https://github.com/esphome/esphome/pull/23377) by [@bdraco](https://github.com/bdraco)
- [lvgl] Round the draw buffer size up to LV_DRAW_BUF_ALIGN [esphome#23403](https://github.com/esphome/esphome/pull/23403) by [@clydebarrow](https://github.com/clydebarrow)
- [bme68x_bsec2] Fix missing alignment causing rp2040 to crash [esphome#23449](https://github.com/esphome/esphome/pull/23449) by [@yeahnope](https://github.com/yeahnope)
- [socket] Keep listening when accept() fails with ENOTCONN [esphome#23392](https://github.com/esphome/esphome/pull/23392) by [@bdraco](https://github.com/bdraco)
- [it8951] Wait for the panel refresh to end before shutdown [esphome#23555](https://github.com/esphome/esphome/pull/23555) by [@clydebarrow](https://github.com/clydebarrow)
- [sht3xd] Wait for the soft reset to finish before measuring [esphome#23298](https://github.com/esphome/esphome/pull/23298) by [@bdraco](https://github.com/bdraco)
- [modem] Restart a modem whose SIM never becomes ready [esphome#23166](https://github.com/esphome/esphome/pull/23166) by [@raetha](https://github.com/raetha)
- [pylontech] Parse battery lines over 200 characters again [esphome#23592](https://github.com/esphome/esphome/pull/23592) by [@bdraco](https://github.com/bdraco)
- [socket] Forget the lwIP pcb when shutdown() closes both directions [esphome#23391](https://github.com/esphome/esphome/pull/23391) by [@bdraco](https://github.com/bdraco)
- [usb_audio] Keep the speaker's ring count from wrapping after a volume change [esphome#23358](https://github.com/esphome/esphome/pull/23358) by [@bdraco](https://github.com/bdraco)

