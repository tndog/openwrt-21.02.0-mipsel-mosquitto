# OpenWrt 21.02.0 mosquitto-client bundle (mipsel_24kc)

Unmodified packages from the OpenWrt 21.02.0 release archive, mirrored here because the
21.02.0 feeds on downloads.openwrt.org often fail (HTTP 503).

Source: https://archive.openwrt.org/releases/21.02.0/packages/mipsel_24kc/packages/

Install on an OpenWrt 21.02.0 mipsel_24kc router (libc, librt, libpthread and libgcc1 are
part of the base system), all on one command line so opkg resolves them against each other:

    opkg install libcares_*.ipk cJSON_*.ipk libmosquitto-nossl_*.ipk mosquitto-client-nossl_*.ipk

| Package | Version | SHA256 |
|---|---|---|
| libcares_1.17.2-1_mipsel_24kc.ipk | 1.17.2-1 | `3407d979f0c0e661e29cad23eaf5a87df5e84e36a233cb770fa02075e4122d71` |
| cJSON_1.7.15-3_mipsel_24kc.ipk | 1.7.15-3 | `b31a53297d0d2e95ed10830e5a6fa8d75ae2079752bdc1582b31b3df64cb345e` |
| libmosquitto-nossl_2.0.15-1_mipsel_24kc.ipk | 2.0.15-1 | `558dde4a5972d083fdb564511675b5ef71b47ba28ac28c81027f8c53c5c78607` |
| mosquitto-client-nossl_2.0.15-1_mipsel_24kc.ipk | 2.0.15-1 | `3cee80087f87226cda281c99d98d6098394596091652c93aef7d7ed36b62a559` |

Licences are those of the upstream projects: c-ares (MIT), cJSON (MIT),
Eclipse Mosquitto (EPL-2.0 / EDL-1.0). See https://github.com/openwrt/packages for the build recipes.
