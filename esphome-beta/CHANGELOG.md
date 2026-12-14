## 2026.12.0b4

[**Read release announcement**](https://beta.esphome.io/changelog/2026.12.0)

- [captive_portal] Require IPv4 [esphome#24088](https://github.com/esphome/esphome/pull/24088) by [@davidcoulson](https://github.com/davidcoulson)
- [web_server_idf] Read the full URL-encoded POST body [esphome#24219](https://github.com/esphome/esphome/pull/24219) by [@jeroen85](https://github.com/jeroen85)
- [core] Reduce stack usage during component teardown [esphome#24218](https://github.com/esphome/esphome/pull/24218) by [@jeroen85](https://github.com/jeroen85)
- [cc1101] Keep the remote_transmitter signal on GDO0 on ESP32 when gdo0_pin is set [esphome#24188](https://github.com/esphome/esphome/pull/24188) by [@RamsetTV](https://github.com/RamsetTV)
- [core] Move the skipped DST hour forward in negative-DST zones [esphome#24230](https://github.com/esphome/esphome/pull/24230) by [@bdraco](https://github.com/bdraco)
- [thermostat] Start min_cooling_off_time when leaving the drying action [esphome#24277](https://github.com/esphome/esphome/pull/24277) by [@Style12341](https://github.com/Style12341)
- [improv_serial][logger] Fix truncated Improv responses on ESP32 USB CDC [esphome#24287](https://github.com/esphome/esphome/pull/24287) by [@francescopace](https://github.com/francescopace)
- [esp32_ble_tracker] Do not log every scan result at VERY_VERBOSE [esphome#24252](https://github.com/esphome/esphome/pull/24252) by [@bdraco](https://github.com/bdraco)
- [esp32] Add require_mbedtls_curve25519() to keep Curve25519 without TLS [esphome#24094](https://github.com/esphome/esphome/pull/24094) by [@bdraco](https://github.com/bdraco)
- [ble_device_base] Skip the parsed advertisement dump when very verbose is lowered at run time [esphome#24255](https://github.com/esphome/esphome/pull/24255) by [@bdraco](https://github.com/bdraco)
- [esp8266] Pause the soft watchdog while erasing the preferences sector [esphome#24124](https://github.com/esphome/esphome/pull/24124) by [@bdraco](https://github.com/bdraco)
- [wifi] Start the fallback AP on a 5 GHz channel in 5 GHz only band mode [esphome#24279](https://github.com/esphome/esphome/pull/24279) by [@bdraco](https://github.com/bdraco)
- [ota] Retry over TCP after the upload fails over UDP [esphome#24224](https://github.com/esphome/esphome/pull/24224) by [@bdraco](https://github.com/bdraco)
- [esp32_ble] Bound the events handled per loop pass and keep queue slots for non scan events [esphome#24246](https://github.com/esphome/esphome/pull/24246) by [@bdraco](https://github.com/bdraco)
- [bluetooth_proxy] Log one line per advertisement batch instead of one per advertisement [esphome#24253](https://github.com/esphome/esphome/pull/24253) by [@bdraco](https://github.com/bdraco)
- [logger] Fix the task log buffer race and bound the per loop drain [esphome#24245](https://github.com/esphome/esphome/pull/24245) by [@bdraco](https://github.com/bdraco)
- [api] Skip message dump work that is never logged and keep the dump buffer off the send path [esphome#24254](https://github.com/esphome/esphome/pull/24254) by [@bdraco](https://github.com/bdraco)
- [esp32][openthread] Only allocate the PSA persistent key slots that components request [esphome#24214](https://github.com/esphome/esphome/pull/24214) by [@bdraco](https://github.com/bdraco)

