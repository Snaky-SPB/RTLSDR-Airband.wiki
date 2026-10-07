RTLSDR-Airband can record raw I/Q data of any configured narrowband channel.
Recorded data can be demodulated or analyzed with external digital signal
processing software, like GNURadio or csdr.

**Note:** This output type cannot be attached to mixers.

## Syntax

`outputs` is a list of outputs where the audio stream of a particular channel
is to be routed. An output is a group of settings enclosed in braces `{ }`. The
number of outputs per channel is unlimited.

```text
outputs: (
  {
    type = "rawfile";
    directory = "/home/pi";
    filename_template = "TOWER";
#   split_on_transmission = false;
#   include_freq = false;
#   continuous = false;
#   append = true;
#   dated_subdirectories = true;
#   discontinuity_tone = true;
#   split_min_file_time = 1.0;
#   split_max_file_time = 3600;
#   split_max_idle_time = 0.5;
  }
);
```

Want more outputs? Just repeat the braced section several times and separate
individual sections with a comma, like this:

```text
outputs: (
  {
    # ... settings for output 1
  },
  {
    # ... settings for output 2
  }
# , ... more outputs here
);
```

Remember, do not put a comma after the closing brace of the last output. This
is a syntax error.

## Explanation of keywords

* `type` (string, required) - type of this output. Put "rawfile" here.
* `directory` (string, required) - the directory path where output files will
  be stored. It must be created beforehand.
* `filename_template` (string, required) - the file name prefix. RTLSDR-Airband
  appends the current date and UTC time to it and creates a new file on top of
  every hour. A .cf32 suffix is added automatically.
* `continuous` (boolean, optional) - whether RTLSDR-Airband shall record the
  data continuously (true) or skip silence periods when squelch is closed
  (false). The default is false.
* `split_on_transmission` (boolean, optional) - if enabled, it caused a new
  file to be created for every transmission heard on the channel. The default
  is false. If enabled, then `continuous` option must be disabled.
* `include_freq` (boolean, optional) - if enabled, it causes the current
  channel frequency to be appended to the filename. This is especially useful
  when operating in scan mode with `split_on_transmission` feature enabled, as
  it makes it easy to find out the frequency of each saved transmission. The
  default is false.
* `append` (boolean, optional) - if set to true (the default), RTLSDR-Airband
  will append the recording to the file, if it already exists. When false, the
  old file will be overwritten.
* `dated_subdirectories` (boolean, optional) - if set to true (default is false),
  output files will be placed in dated subdirectories with the format 
  `<directory>/YYYY/MM/DD`
* `discontinuity_tone` (boolean, optional, this fork) - when true (the
  default), a beep marker sequence is inserted before continuing a
  pre-existing file, marking the recording discontinuity. Set to false to
  append silently.
* `split_min_file_time` (number, optional) - the minimum length in seconds of
  a squelch activity for a file to be created at all: activity data is
  buffered and the file appears only once the activity outlives this value.
  Applies to both split and hourly outputs (`continuous` excepted). Must be
  at least 1.0, since file names carry a timestamp with 1-second resolution.
  Overrides the global setting of the same name. The default is 1.0. See
  [Activity buffering and split file times](Configuring-file-outputs#activity-buffering-and-split-file-times).
* `split_max_file_time` (number, optional) - with `split_on_transmission`
  enabled, the maximum time in seconds a file stays open, counted from the
  moment the file was created. Must be at least 1.0. Overrides the global
  setting of the same name. The default is 3600 (one hour).
* `split_max_idle_time` (number, optional) - with `split_on_transmission`
  enabled, how long in seconds no data may be written before the activity
  ends and the file is closed. Must be greater than 0. Overrides the global
  setting of the same name. The default is 0.5.

## Activity buffering and split file times

`split_min_file_time`, `split_max_file_time` and `split_max_idle_time` work the
same way as for audio file outputs. See
[Activity buffering and split file times](Configuring-file-outputs#activity-buffering-and-split-file-times).

## Format of recorded data

Recorded I/Q data is saved as complex float 32-bit, little endian (hence the
cf32 file name suffix).

Sampling rate of the recording is:

* 8000 samples (I/Q pairs) per second when RTLSDR-Airband has been built with
  NFM support disabled
* 16000 samples (I/Q pairs) per second when RTLSDR-Airband has been built with
  NFM support enabled

## Postprocessing examples

### csdr

Demodulating AM from I/Q file using [csdr](https://github.com/simonyiszk/csdr)
and playing it with mplayer:

```text
cat filename.cf32 | csdr amdemod_cf | csdr fastdcblock_ff  | csdr agc_ff 200 0.2 0.05 0.000001 | csdr limit_ff | csdr convert_f_s16 | mplayer -cache 1024 -quiet -rawaudio samplesize=2:channels=1:rate=16000 -demuxer rawaudio -
```

**Note:** substitute `rate=16000` with `rate=8000` if you have built
RTLSDR-Airband with NFM disabled.

Demodulating NFM from I/Q file:

```text
cat filename.cf32 | csdr fmdemod_quadri_cf | csdr limit_ff | csdr deemphasis_wfm_ff 16000 100e-6 | csdr convert_f_s16 | mplayer -cache 1024 -quiet -rawaudio samplesize=2:channels=1:rate=16000 -demuxer rawaudio -
```

### GNUradio

You can use the recorded file as an input to your GNUradio flowgraph. Just use
File Source block, set the correct file path, set the "Output type" property to
"Short" and "Vec length" to 1.

Now you may want to read about configuring other output types for your
channels:

* [[Icecast|Configuring Icecast outputs]]
* [[PulseAudio|Configuring PulseAudio outputs]]
* [[UDP audio stream|Configuring UDP outputs]]
* [[Audio file|Configuring file outputs]]

or jump straight to:

* [[Running]]
