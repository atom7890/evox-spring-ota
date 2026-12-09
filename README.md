# evox-spring-ota

OTA metadata for Evolution X on the Redmi 15 5G (spring).

- `updates/spring.json` is read by the Evolution X Updater. Each entry in `response` needs
  `filename`, `download`, `sha256`, `size`, `timestamp` and `version`. `buildtype`, `maintainer`,
  `forum`, `firmware`, `os_patch_level`, `os_sdk_level`, `ota_property_files` and `paypal` are optional.
- `changelog/spring.txt` is the plain-text changelog shown in the Updater.
