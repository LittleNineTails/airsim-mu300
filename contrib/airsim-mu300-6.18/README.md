# U30 Air 6.18.67 audio / DSP adaptation (experimental)

This directory is an experimental, self-contained recipe for running the AirSIM audio stack on the MU-300
OpenWrt image with Linux **6.18.67** (`v2026.12.08.1`). It is not part of the default installer and does not
change the supported 5.4.254 audio profile. The upstream project currently records 6.18.60 as an unverified
reference and keeps 6.18 audio installation disabled.

The recipe was developed and tested on a U30 Air with AirSIM R29 and R30:

| Item | Tested value |
| --- | --- |
| Kernel | 6.18.67 (MU-300 `v2026.12.08.1`) |
| Kernel config SHA-256 | `10d31850767b06e6fb7d5f115ad780efecfe7ef45eeebceff750d383e4a6a906` |
| AirSIM | `0.1.0-r29`, `0.1.0-r30` |
| Audio modules | 25 modules built from the pinned mainline audio tree (see `build.sh`) |
| DSP memory | 9 MiB reserved early at `0xaf700000`; `audio_reserve` `missing=0` |
| Evidence | kernel boot + DSP reservation, sound card and voice PCM endpoints, AirSIM `audio_available: true`; real-device two-way call confirmed by the device owner on the earlier 6.18.60 recipe and audio stack startup confirmed on 6.18.67 |

## Why it is here

AirSIM's U30 Air installer currently validates only `5.4.254-gb50db5b6224c`, and the develop branch states that
6.18.60/7.3.1 lack this project's reproducible configuration, full symbol ABI check and device validation. This
recipe is the working 6.18 counterpart:

- a pinned audio build for 6.18.67 (`build.sh`, `ci/build.yml`);
- an early DSP reservation kernel Image build (`boot/dsp-reserve.dts`, `ci/dsp-kernel.yml`);
- an R29/R30 `audio-preflight` extension for 6.18 (`patches/audio-preflight.6.18-series`);
- the device-side activation script (`scripts/apply-r29-6.18.sh`);
- deployment, validation and rollback notes under `docs/`.

The kernel Image is required because the stock 6.18 kernel has no early DSP reserve. It is built against
`dikeckaan/mu300-linux` and includes the bq256xx / PD 3 A power patches proposed separately in
[dikeckaan/mu300-linux#584](https://github.com/dikeckaan/mu300-linux/pull/584); those are not required for
audio. If the upstream project adopts a different kernel-package path, the DSP reservation DTS and the pinned
build inputs are the pieces to keep.

## Build and installation

The files in `ci/` are the GitHub Actions workflows used in the external repository
[LittleNineTails/airsim-mu300-6.18](https://github.com/LittleNineTails/airsim-mu300-6.18); they are kept here
for reproducibility and are not active under `contrib/`. The short version:

1. Build the audio modules from the pinned source (`sh build.sh` on an arm64 host with Docker) and the early
   reservation Image (`ci/dsp-kernel.yml`).
2. Install the Image with the MU-300 updater, reassemble the kernel bundle with the LK stub as described in
   `docs/dsp-kernel-6.18.67.md`, and reboot into 6.18.67.
3. Stage the audio modules under `airsim-audio-618-trial` and apply the preflight/activation script as in
   `docs/dsp-kernel-6.18.67.md` and `docs/deployment.md`.
4. Check `audio_reserve` `missing=0`, the sound card/PCM endpoints, and AirSIM `audio_available: true`; test
   two-way call audio on the device.

The external project's CI artifacts are `u30air-6.18.67-audio-candidate` and
`u30air-6.18.67-early-dsp-kernel-candidate`; the build is reproducible from the commits and hashes in
`build.sh`.

## Limits

- Only 6.18.67 is covered; 7.3 and other 6.18 patch levels are not claimed.
- The recipe changes the installed AirSIM preflight and relies on a staged trial module directory. It is not a
  replacement for the signed 5.4 audio bundle or a release-quality 6.18 package.
- Real two-way call acceptance for the 6.18.67 audio stack is still worth repeating after the latest module
  rebuild; `audio_available` and call setup are not a substitute for hearing both directions.
- The kernel Image and audio modules are not distributed in this repository. Building them uses the pinned
  upstream sources and the scripts here.

Feedback on whether to keep this as an external recipe, or to turn it into a first-class 6.18 profile in the
installer and audio catalog, is welcome.
