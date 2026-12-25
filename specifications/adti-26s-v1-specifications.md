# ADTi 26S V1 specifications

[Documentation home](../README.md) ·
[Flight controller connection guide](../guides/flight-controller-connection.md)

Source: official product page [https://www.adti.camera/products/adti-26mp-26s-v1-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-26mp-26s-v1-surveyor-lite-drone-mapping-cameras) (accessed 2026-12-24).
Values are reproduced from that page; anything not stated there is
marked "Not specified" rather than inferred.

| Item | Value |
| --- | --- |
| Sensor | Sony IMX571 CMOS, APS-C, 26.1 effective megapixels |
| Image processor | Socionext Milbeaut |
| Sensor size | 23.4 × 15.6 mm (365.04 mm²) |
| Pixel pitch | 4.88 µm as listed on the product page — to confirm |
| Focal length multiplier | 1.0x as listed on the product page |
| Aspect ratio | 3:2 |
| Color filter / AA filter | RGBG / None |
| Color depth | 25.6 bits |
| Maximum effective ISO | 2,749 |
| Image resolutions | 6192 × 4128 (26 MP, 3:2); 4800 × 3200 (15.4 MP); 3680 × 2456 (9.0 MP); 2400 × 1600 (3.8 MP) |
| Image file format | JPEG |
| Continuous shooting | 2.0 frames/second |
| Shutter | Mechanical shutter; max shutter speed 0.7 s, 1 s recommended |
| Recommended shutter interval | 1.0 s per capture |
| Video | 1920×1080 (60p, 28 Mbps); 640×480 (30p, 3 Mbps); MP4 |
| HD video out | Yes, HDMI |
| Lens options | 16 mm (24.5 mm equiv., FOV 89°, distortion <0.01%), 25 mm (37.5 mm equiv., FOV 59°, distortion <0.5%), 35 mm (52 mm equiv., FOV 45°, distortion <0.02%); all manual fixed focus (ortho), non-interchangeable, F5.6 |
| Focus | Manual focus only (fixed focus) |
| Housing | Full aluminum structure |
| Camera size | 5.8 × 5.8 × 2.3 cm |
| Weight with lens | 122 g (aluminum case); page intro also states 120 g |
| Package size / weight | 14.5 × 10 × 6 cm / 500 g |
| Power | 12–24 V DC (LiPo or Li-ion) |
| Operating temperature | −10 to 40 °C |
| Trigger interface | Not specified in detail on the product page — confirm wiring/pins in the user manual |
| Geotagging / POS | Built-in multi-interface hot-shoe output for PPK; direct geotagging optional and requires POS&CTRL module |
| MAVLink / SDK | Not specified on the product page — confirm before assuming MAVLink/QGC camera control |

## To confirm

- Trigger wiring/pins and MAVLink/SDK support not specified on the page; pixel pitch listed as 4.88 µm and weight as both 120 g and 122 g — to confirm.
