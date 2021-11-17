> *My volume on Spotify is 100% and it's still too quiet!*

Have you tried turning the volume up using the command `alsamixer`?
If you still don't get satisfactory results, try adding `--normalisation-pregain 2`
to VOLUME_ARGS in the configuration file to increase the initial volume.

> *My Raspberry Pi does not use my USB sound card!*

Well 1st let's find your DAC (USB sound card) with `aplay`.

`aplay -l` should output something that looks like this:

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

Now edit `/etc/asound.conf`. (It may or may not already exist.)

Add:

```
defaults.ctl.card <your DAC's card #>
defaults.pcm.card <your DAC's card #>
```

In the example above the DAC's card # is 2 so:

```
defaults.ctl.card 2
defaults.pcm.card 2
```
Now you can test it out with:

```
speaker-test -c2 -l1
```

If you hear noise you're good to go. Your DAC is configured as the default sound device.

> *The audio output buzzes a few seconds after audio stops!*

This is likely to be ALSA's Dynamic Audio Power Management (DAPM) shutting down
the sound module of your device to save power. If you want to disable this feature,
create a file called `snd_soc_core.conf` in `/etc/modprobe.d` with this line in:
```
options snd_soc_core pmdown_time -1
```
Once you reboot and play some sound, the issue should be gone.

> *Other issues*

File an issue and if we get it sorted, I'll add to this list.