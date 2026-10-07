# Configuring wideband_scan devices

`mode = "wideband_scan"` is an alternative to multichannel and scan modes. The device covers a continuous frequency range instead of a fixed channel list. RTLSDR-Airband continuously measures signal power on a regular grid across the range, automatically detects active carriers and demodulates up to `max_active_carriers` of them simultaneously. Each detected carrier is treated like a regular channel at its detected frequency; when a carrier disappears, its slot is released.

This mode is useful for monitoring services with unknown or rotating frequencies (mobile/land-mobile radio, ad-hoc aviation ground activity) without enumerating frequencies in advance.

## Syntax

```text
devices: (
  {
    type = "rtlsdr";
    # ... common device settings: serial/index, gain, correction
    mode = "wideband_scan";
    freq_from = 172.0;
    freq_to = 173.5;
#   channel_step = 12.5;
#   max_active_carriers = 8;
#   modulation = "am";
#   squelch_snr_threshold = 9.54;
#   freq_blacklist = ( 172.500, 172.600 );
    outputs: (
      {
        type = "file";
        directory = "/var/log/radio";
        filename_template = "SCAN-mobile";
      }
    );
  }
);
```

A wideband_scan device has **no `channels` section** - channels in this section are a configuration error. Outputs are defined at the device level, and only `type = "file"` outputs are allowed (one or more). `include_freq` is turned on for them forcibly, because all slots share one filename template and the frequency must distinguish the files.

## Explanation of keywords

* `mode` (string, required) - set to `"wideband_scan"`.
* `freq_from`, `freq_to` (number, required) - range boundaries, in MHz (or Hz as an integer). The device center frequency is computed as the middle of the range; `centerfreq` must not be set.
* `channel_step` (number, optional) - grid step in **kHz**. The default is 12.5 (standard aviation/VHF step). Use 6.25 for PMR-style grids.
* `max_active_carriers` (integer, optional) - how many detected carriers are demodulated at once. The default is 8. When more carriers are active than slots, the strongest ones win.
* `modulation` (string, optional) - `"am"` (default) or `"nfm"` (NFM builds) for all slots.
* `squelch_snr_threshold` (number, optional) - detection threshold in dB over the grid noise floor. It doubles as the squelch opening threshold of the slots. The default is 9.54.
* `squelch_threshold` (number, optional) - fixed squelch level in dBFS instead of automatic. Does not affect carrier detection. Setting both it and `squelch_snr_threshold` produces a warning.
* `freq_blacklist` (list of numbers, optional) - frequencies excluded from detection (MHz as floats, Hz as integers). Each entry is rounded to the nearest grid point, which then never opens squelch and never takes a slot. Entries outside the range are ignored with a warning. Useful for known always-on transmitters that would otherwise occupy a slot forever.
* `sample_rate` - if omitted, it is chosen automatically from the range width (range of about 2.16 MHz maximum at default settings). If set, it must be a multiple of the internal audio rate.

## How detection works

* On every FFT batch, the power of each grid bin is compared against a low percentile of the grid's own noise.
* A bin above the threshold for 3 consecutive batches becomes a carrier and gets a free slot.
* A slot is released after 10 consecutive batches below the threshold.
* A slot's squelch noise floor is seeded from the grid noise estimate when the slot is assigned and then tracked against the current grid noise, so the squelch opens on modulation rather than on the carrier itself.

## Foreground mode

When run with `-f`, the text interface additionally shows the grid signal/noise levels as a rolling scope and the current scan range and per-slot frequencies - handy for tuning `squelch_snr_threshold`, `channel_step` and `freq_blacklist`.

## Notes

* File outputs of a wideband_scan device follow the usual file naming rules: with `split_on_transmission = true` (recommended) each transmission of each carrier goes to its own file stamped with the activity start time and the frequency (see [[Configuring file outputs]]).
* GPU (Broadcom VideoCore) FFT offloading is not supported in this mode.
* This mode is specific to this fork and does not exist in upstream RTLSDR-Airband.
