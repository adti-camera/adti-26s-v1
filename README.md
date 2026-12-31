# ADTi 26S V1 Mapping Camera

The ADTi 26S V1 is a compact 26MP APS-C drone mapping camera (5.8 × 5.8 × 2.3 cm, 120 g per the product page) with a Sony IMX571 sensor and Socionext Milbeaut imaging processor, mechanical shutter with fixed-focus lenses, built-in multi-interface hot-shoe output for PPK, and a full aluminum structure. Direct geotagging is optional and requires the POS&CTRL module.

Official product page: [https://www.adti.camera/products/adti-26mp-26s-v1-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-26mp-26s-v1-surveyor-lite-drone-mapping-cameras)

> This documentation set is prepared from the official ADTi product
> page above. Anything the page does not state is marked as not
> specified / to confirm in the specifications — verify against your
> unit's user manual before integration or flight.

## Highlights

- Sony IMX571 26.1MP APS-C CMOS sensor; Socionext Milbeaut processor
- Mechanical shutter with fixed-focus lens options (16 / 25 / 35 mm)
- Built-in multi-interface hot-shoe output for PPK
- Direct geotagging optional — requires POS&CTRL module
- Full aluminum structure; 5.8 × 5.8 × 2.3 cm
- JPEG stills; MP4 video; HDMI HD video output

## Power

12–24 V DC (LiPo or Li-ion). Avoid noisy, unregulated wall AC-DC adapters; use a clean
supply or the aircraft power system. Recommended shutter interval:
1.0 s per capture.

## Geotagging

Direct geotagging on the 26S V1 is optional and requires the external POS&CTRL module (official product page). Without it, use the built-in hot-shoe output with a PPK workflow.

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- MAVLink control and triggering via the ADTi POS/CONTROL module

Set parameters with ADTi Camera Assistant, or in QGroundControl via the POS/CONTROL module.

## Documentation

- [Specifications](specifications/adti-26s-v1-specifications.md)
- [Flight controller connection and parameters (ArduPilot / PX4)](guides/flight-controller-connection.md)
- [QGroundControl guide](guides/qgroundcontrol.md)
- [Mission Planner guide](guides/mission-planner.md)
- [Camera Assistant software](software/README.md)
- [Documentation history](CHANGELOG.md)

## Notes

- Trigger wiring/pins and MAVLink/SDK support not specified on the page; pixel pitch listed as 4.88 µm and weight as both 120 g and 122 g — to confirm.
