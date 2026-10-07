# Changes in this fork

This repository is a fork of [rtl-airband/RTLSDR-Airband](https://github.com/rtl-airband/RTLSDR-Airband). It tracks upstream and additionally carries features and behavior changes that are not (yet) in the original project.

## Wideband scan mode

A new device mode `mode = "wideband_scan"`: the device covers a continuous frequency range, automatically detects active carriers on a grid and demodulates up to `max_active_carriers` of them simultaneously into files. See [[Configuring wideband scan devices]].

## File output behavior

The file output lifecycle was reworked. These changes apply to all `file` and `rawfile` outputs:

* **Activity buffering.** Audio of each squelch activity is buffered, and a file is created only if the activity outlives `split_min_file_time`. Short bursts (clicks, interference) never create files. This works both in `split_on_transmission` mode and in the plain hourly mode.
* **Split file names** in `split_on_transmission` mode are stamped with the activity **start** time, not the file creation time.
* **Hourly files** are created only when an activity outlives `split_min_file_time`, stay open until the hour boundary (no idle closing), and receive one trailing silence batch when the activity ends.
* **`split_max_file_time`** (split mode) is measured from file creation; it no longer has to be greater than `split_min_file_time`. Validated constraints are now: `split_min_file_time >= 1.0`, `split_max_file_time >= 1.0`, `split_max_idle_time > 0`.
* **`discontinuity_tone`** (boolean, default `true`) newly controls the beep markers appended when resuming a pre-existing file; set it to `false` to disable them. See [[Configuring file outputs]].
* Slot retune / retune away from a wideband carrier drops the buffered activity instead of flushing a partial file.

## Configuration warnings

Silently-ignored configuration mistakes are now reported at startup, instead of being swallowed:

* `freqs` present on a channel in multichannel mode;
* `freq` present on a channel in scan mode;
* a mixer that no channel connects to via `outputs { type = "mixer"; name = ... }`.

## Service auto-restart

The shipped systemd unit (`init.d/rtl_airband.service`) now uses `Restart=always` with `RestartSec=10s` and a start rate limit (30 restarts per 5 minutes). If all SDR devices fail transiently (eg. a USB dongle disappearing after a hub reset), the service restarts and recovers on its own instead of staying stopped. Misconfiguration still stops the service (it fails at startup within the rate limit window).

## Docker image

The container image is now based on Alpine Linux, which gives native `linux/arm/v6` support (Raspberry Pi v1/Zero) without Debian's dropped armel base. The fork does not publish pre-built images to ghcr.io — build the image locally from the `Dockerfile` (see [[Installation]]).
