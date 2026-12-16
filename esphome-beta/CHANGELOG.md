## 2026.12.1

[**Read release announcement**](https://beta.esphome.io/changelog/2026.12.0)

- [usb_host] Read descriptor strings without a pointer into the packed struct [esphome#23751](https://github.com/esphome/esphome/pull/23751) by [@bdraco](https://github.com/bdraco)
- [ruuvi_ble] Ignore Ruuvi records too short to hold a frame [esphome#24422](https://github.com/esphome/esphome/pull/24422) by [@bdraco](https://github.com/bdraco)
- [core] Name frame_reader template parameters so short macros cannot collide [esphome#24404](https://github.com/esphome/esphome/pull/24404) by [@bdraco](https://github.com/bdraco)
- [web_server_idf] Check the Digest uri against the request target [esphome#24426](https://github.com/esphome/esphome/pull/24426) by [@bdraco](https://github.com/bdraco)
- [esp32_camera_web_server] Stop other sites from reading the camera stream [esphome#24431](https://github.com/esphome/esphome/pull/24431) by [@bdraco](https://github.com/bdraco) (breaking-change)
- [api] Close keyless connections when the provisioning window closes [esphome#24430](https://github.com/esphome/esphome/pull/24430) by [@bdraco](https://github.com/bdraco)
- [wifi] Turn off ESP-IDF 6's WPA3 compatible mode by default [esphome#24421](https://github.com/esphome/esphome/pull/24421) by [@swoboda1337](https://github.com/swoboda1337)
- [logger] Bound thread name copies by the thread name buffer size [esphome#24407](https://github.com/esphome/esphome/pull/24407) by [@bdraco](https://github.com/bdraco)
- [api] Dial a remembered link-local client on the current interface [esphome#24342](https://github.com/esphome/esphome/pull/24342) by [@bdraco](https://github.com/bdraco)

