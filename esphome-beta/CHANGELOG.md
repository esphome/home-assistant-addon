## 2026.12.0b3

[**Read release announcement**](https://beta.esphome.io/changelog/2026.12.0)

- [i2s_audio] Use smaller speaker DMA buffers when code runs from PSRAM [esphome#23822](https://github.com/esphome/esphome/pull/23822) by [@kahrendt](https://github.com/kahrendt) (new-feature)
- [adc] Set default_vref only on the ESP32 [esphome#23989](https://github.com/esphome/esphome/pull/23989) by [@swoboda1337](https://github.com/swoboda1337)
- [bl0940] Go back to the configured power and energy scale when calibrations return to 0 % [esphome#24001](https://github.com/esphome/esphome/pull/24001) by [@bdraco](https://github.com/bdraco)
- [esp32] Only erase the NVS partition for errors that an erase fixes [esphome#24045](https://github.com/esphome/esphome/pull/24045) by [@bdraco](https://github.com/bdraco)
- [usb_audio] Bump usb_host_uac to 1.5.1 and allocate the driver ring buffer in PSRAM [esphome#24036](https://github.com/esphome/esphome/pull/24036) by [@ChristophCaina](https://github.com/ChristophCaina)
- Bump bundled esphome-device-builder to 1.30.0 [esphome#24058](https://github.com/esphome/esphome/pull/24058) by [@esphome[bot]](https://github.com/apps/esphome)
- [esp32] Keep overridden built-in components in the cached ESP-IDF component list [esphome#24051](https://github.com/esphome/esphome/pull/24051) by [@bdraco](https://github.com/bdraco)
- [http_request] Send the request body without copying it [esphome#24050](https://github.com/esphome/esphome/pull/24050) by [@bdraco](https://github.com/bdraco)
- [usb_audio] Expose USB speaker availability [esphome#24057](https://github.com/esphome/esphome/pull/24057) by [@balloobbot](https://github.com/balloobbot)
- [rx8111] Keep an asserted alarm interrupt while programming alarms [esphome#24048](https://github.com/esphome/esphome/pull/24048) by [@techdregs](https://github.com/techdregs)
- [ds2484] Wait for the busy bit by time, not by read count [esphome#23296](https://github.com/esphome/esphome/pull/23296) by [@adeepn](https://github.com/adeepn)
- [usb_host] Wait longer after a hub port reset [esphome#24074](https://github.com/esphome/esphome/pull/24074) by [@martijnbuts](https://github.com/martijnbuts)
- Bump bundled esphome-device-builder to 1.30.1 [esphome#24083](https://github.com/esphome/esphome/pull/24083) by [@esphome[bot]](https://github.com/apps/esphome)

