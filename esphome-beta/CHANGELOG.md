## 2026.12.3

[**Read release announcement**](https://beta.esphome.io/changelog/2026.12.0)

- [wireguard] Bump wireguard to 0.4.9 and use the ESP-IDF registry component on ESP32 [esphome#24649](https://github.com/esphome/esphome/pull/24649) by [@swoboda1337](https://github.com/swoboda1337)
- Default CCACHE_COMPILERCHECK to content [esphome#24657](https://github.com/esphome/esphome/pull/24657) by [@M7MEDpro](https://github.com/M7MEDpro)
- [esp8266][uart] Start a UART TX pin at its idle level at boot [esphome#24643](https://github.com/esphome/esphome/pull/24643) by [@bdraco](https://github.com/bdraco)
- [esp32_ble] Keep Bluedroid L2CAP logs at error level and log the refused connection parameters [esphome#24678](https://github.com/esphome/esphome/pull/24678) by [@bdraco](https://github.com/bdraco)
- [api] Apply the timezone from Home Assistant before the time [esphome#24813](https://github.com/esphome/esphome/pull/24813) by [@timotejkov](https://github.com/timotejkov)
- [wifi] Compare roam candidates with the stronger reading of the connected access point [esphome#24709](https://github.com/esphome/esphome/pull/24709) by [@bdraco](https://github.com/bdraco)
- [wifi] Fix ESP8266 crash in cnx_node_search when the fallback AP is turned off [esphome#24860](https://github.com/esphome/esphome/pull/24860) by [@bdraco](https://github.com/bdraco)
- [http_request] Send the request body without copying it on ESP8266 and RP2040 [esphome#24828](https://github.com/esphome/esphome/pull/24828) by [@bdraco](https://github.com/bdraco)
- [uart] Stop ESP8266 software serial TX from tripping the Wi-Fi watchdog at 1200 baud [esphome#24812](https://github.com/esphome/esphome/pull/24812) by [@bdraco](https://github.com/bdraco)

