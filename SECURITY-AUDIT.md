# Dependency audit: 2026-12-23

Tracking: [brkpplr/robo-hexa#1](https://github.com/brkpplr/robo-hexa/issues/1).
Review by 2027-01-22.

GitHub Dependabot returned zero. OSV returned no advisories for vendored
`rpi-ws281x` 5.0.0 or `mpu6050` 1.2. The vendored C library CMake has no
external `FetchContent` dependency. Client and Raspberry Pi imports include
unpinned PyQt, NumPy, OpenCV, Pillow, `smbus`, `spidev`, and other runtime
packages. No complete native dependency audit is possible for those imports.
Keep the issue open until external dependencies are inventoried and
reproducible audit coverage or explicit limitations are documented.
