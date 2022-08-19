**Raspotify is built on and for Debian Stable and requires Debian Stable or a Debian Stable based/compatible OS.**

armhf, arm64 and amd64 builds are provided. [Support for ARMv6 (Pi v1 and Pi Zero v1.x) has been dropped.](https://github.com/dtcooper/raspotify/commit/345f15c5d695736db8f90d1acc7e542803db5ca0)
###
#
**This is a very basic guide that assumes a clean headless Debian install.**

These instructions will install and configure Raspotify and will reconfigure system wide audio settings.

*You probably shouldn't follow these instructions on desktop systems.* 

*If following these instructions breaks your system you get to keep the debris.* 
#
## Install
```
sudo apt-get -y install curl && curl -sL https://dtcooper.github.io/raspotify/install.sh | sh
```
## Configure Output
### List audio cards:
```
aplay -l
```
Example output:
```
**** List of PLAYBACK Hardware Devices ****
card 0: Generic [HD-Audio Generic], device 3: HDMI 0 [HDMI 0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 0: Generic [HD-Audio Generic], device 7: HDMI 1 [HDMI 1]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 0: Generic [HD-Audio Generic], device 8: HDMI 2 [HDMI 2]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: DAC [JDS Labs Element DAC], device 0: USB Audio [USB Audio]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: DAC [JDS Labs Element DAC], device 1: USB Audio [USB Audio #1]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```
### Find your audio card's supported formats and bit-depths:
```
aplay -Dhw:"your DACs actual card #" --dump-hw-params /usr/share/sounds/alsa/Front_Right.wav
```
For example:
```
aplay -Dhw:0 --dump-hw-params /usr/share/sounds/alsa/Front_Right.wav
```
Example output:
```
ACCESS:  MMAP_INTERLEAVED RW_INTERLEAVED
FORMAT:  S16_LE S24_3LE S24_LE S32_LE
SUBFORMAT:  STD
SAMPLE_BITS: [16 32]
FRAME_BITS: [32 64]
CHANNELS: 2
RATE: [8000 192000]
PERIOD_TIME: (166 8192000]
PERIOD_SIZE: [32 65536]
PERIOD_BYTES: [256 524288]
PERIODS: [2 4096]
BUFFER_TIME: (333 16384000]
BUFFER_SIZE: [64 131072]
BUFFER_BYTES: [256 524288]
TICK_TIME: ALL
--------------------
```
### Edit `/etc/asound.conf`. (It may or may not already exist.)
*Choose the highest supported `FORMAT` and desired sampling rate.*

*Avoid resampling by choosing `44100`, if `44100` is in the `RATE` range, otherwise use `48000` or the lowest integer multiple of either.*

Add:
```
defaults.ctl.card "your DACs actual card #"
defaults.pcm.card "your DACs actual card #"
defaults.pcm.dmix.rate "the actual rate that you want"
defaults.pcm.dmix.format "the actual format you want"
```
For example:
```
defaults.ctl.card 2
defaults.pcm.card 2
defaults.pcm.dmix.rate 44100
defaults.pcm.dmix.format S32_LE
```
## Resampling
*Skip this if don't* **need** *to resample.*

### Install higher quality sample rate converters: 
```
sudo apt install -y --no-install-recommends libasound2-plugins
```
### List the available sample rate converters:
```
echo "$(ls /usr/lib/*/alsa-lib | grep "libasound_module_rate_")" | sed -e "s/^libasound_module_rate_//" -e "s/.so$//"
```
### Choose a sample rate converter:
Edit `/etc/asound.conf`:

Add:
```
defaults.pcm.rate_converter "the actual converter you want"
```
For example:
```
defaults.pcm.rate_converter speexrate_medium
```
*`speexrate_medium` is a good default. Lower spec devices and SBC's may struggle with `speexrate_best`.*
## Test it
*This will play a noise test tone to verify everything is configured correctly.*

 ***Turn your volume down to a reasonable level 1st!!!***
```
speaker-test -c2 -l1
```
## Configure `librespot`

### Edit `/etc/raspotify/conf`

*`librespot` doesn't care about the endianness (the `LE` or `BE` at the end) it will take care of that for us.*

To set the format change:
```
# Output format {F64|F32|S32|S24|S24_3|S16}. Defaults to S16.
#LIBRESPOT_FORMAT="S16"
```
To:
```
# Output format {F64|F32|S32|S24|S24_3|S16}. Defaults to S16.
LIBRESPOT_FORMAT="the actual format you want"
```
For example:
```
# Output format {F64|F32|S32|S24|S24_3|S16}. Defaults to S16.
LIBRESPOT_FORMAT="S32"
```
If you're not limited by data caps or connection speeds you may also want set the audio quality to 320kbps by changing:
```
# Bitrate (kbps) {96|160|320}. Defaults to 160.
#LIBRESPOT_BITRATE="160"
```
To:
```
# Bitrate (kbps) {96|160|320}. Defaults to 160.
LIBRESPOT_BITRATE="320"
```