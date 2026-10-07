# Global Settings

## Syntax

The following shows all global parameters with optional ones commented out and
their default values shown:

```
# fft_size = 512;
# multiple_demod_threads = false;
# multiple_output_threads = false;
# pidfile = "/run/rtl_airband.pid";
# stats_filepath = "";
# localtime = false;
# log_scan_activity = false;
# shout_metadata_delay = 3;
# tau = 200;
# split_min_file_time = 1.0;
# split_max_file_time = 3600;
# split_max_idle_time = 0.5;

devices: ( ... );
mixers: { ... };    # optional
```

## Explanation of keywords

* `fft_size` (integer, optional) - See [Tweaking sampling rate and FFT size](Tweaking-sampling-rate-and-FFT-size).
* `multiple_demod_threads` (boolean, optional) - See [Multithreaded operation](Multithreaded-operation).
* `multiple_output_threads` (boolean, optional) - See [Multithreaded operation](Multithreaded-operation).
* `pidfile` (string, optional) - See [Changing PID file location](Changing-PID-file-location)
* `stats_filepath` (string, optional) - See [Channel usage statistics](Channel-usage-statistics)
* `localtime` (boolean, optional) - If output filename timestamps should be in UTC (default) or local timezone (set to `true`)
* `log_scan_activity` (boolean, optional) - See [Logging activity of scanned frequencies](Logging-activity-of-scanned-frequencies).
* `shout_metadata_delay` (int, optional) - Number of seconds before first metadata tag, valid range 0-32 inclusive.
* `tau` (int, optional) - Global value, can be overridden at a per-device and per-channel level, see [NFM deemphasis](NFM-deemphasis)
* `split_min_file_time` (number, optional) - Global default for `file` and `rawfile` outputs: an activity must outlive this time for a file to be created at all (both split and hourly outputs). Can be overridden per output. See [Activity buffering and split file times](Configuring-file-outputs#activity-buffering-and-split-file-times).
* `split_max_file_time` (number, optional) - As above. Applies to `split_on_transmission` outputs, rotates the file by its age.
* `split_max_idle_time` (number, optional) - As above. Applies to `split_on_transmission` outputs, ends an activity on silence.

The three global split file times are checked when the config is loaded: `split_min_file_time` must be at least 1.0, `split_max_file_time` must be at least 1.0, and `split_max_idle_time` must be greater than 0.


For configuring `devices` see:
* [Configuring RTLSDR devices](Configuring-RTLSDR-devices)
* [Configuring MiriSDR devices](Configuring-MiriSDR-devices)
* [Configuring SoapySDR devices](Configuring-SoapySDR-devices)

For configuring `mixers` see [Configuring mixers](Configuring-mixers).
