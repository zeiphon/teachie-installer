# Teachie Beachie installer (tracking-free build)

Install page: **https://zeiphon.github.io/teachie-installer/**

This is the installer for [Teachie Beachie](https://github.com/davydegravy/teachie-beachie-fm1) 0.2, built on SLOOP 3.4.2. Teachie Beachie is free firmware for the M-VAVE FM-1 that teaches you the synth in thirty lessons. The page installs the firmware and the lessons over USB MIDI through [m-bootloader](https://github.com/jvitkauskas/m-bootloader). You need Chrome or Edge, on a computer or on Android.

## What's different from the official page

There is only one change, in `tools/teachie_page.py`: the build no longer adds the GoatCounter visit counter or the Google Search Console verification tag. The page doesn't load anything from other sites and sends nothing except to your FM-1. The firmware and the lessons are byte-for-byte the same as an unmodified build. `no-tracking.patch` holds the change.

## Source and build

- Upstream: [davydegravy/teachie-beachie-fm1](https://github.com/davydegravy/teachie-beachie-fm1) at commit `4161ce1`, plus `no-tracking.patch`.
- Build: `bash fw/build.sh /path/to/pi32v2-llvm/bin`, using the toolchain [pi32v2-llvm](https://github.com/jvitkauskas/pi32v2-llvm) `pi32v2-23.1.5-2`. The output is `build/fw/installer-fm1.html`, which is published here as `index.html`.

## License and credits

Teachie Beachie is GPL-3.0 (see `LICENSE`) and is by davydegravy. It is built on [SLOOP 3](https://github.com/isod89/sloop3-fm1); the SLOOP project doesn't make or support Teachie Beachie. Neither is made or endorsed by M-VAVE. This unofficial rebuild isn't supported by the Teachie Beachie author.

**Installing third-party firmware is at your own risk.** Keep the backup the page makes. Teachie Beachie has only been tested on FM-1s with the original flash chip. It hasn't been tried on units with the newer UCUN UC25HQ80 chip.
