Some debugging info

drm.debug
---------

The [drm.debug](https://www.kernel.org/doc/html/latest/gpu/drm-internals.html#c.drm_debug_category) module parameter controls what is logged to the kernel log.

```
# Log DRIVER and KMS category
# add to kernel command line: drm.debug=0x06
# OR
$ echo 0x06 | sudo tee /sys/module/drm/parameters/debug

$ dmesg
[  951.635637] [drm:mipi_dbi_fb_dirty [drm_mipi_dbi]] Flushing [FB:36] 8x8+88+232
[  951.635715] [drm:mipi_dbi_typec3_command [drm_mipi_dbi]] cmd=2a, par=00 58 00 5f
[  951.636029] [drm:mipi_dbi_typec3_command [drm_mipi_dbi]] cmd=2b, par=00 e8 00 ef
[  951.636326] [drm:mipi_dbi_typec3_command [drm_mipi_dbi]] cmd=2c, len=128

```


Backlight
---------

```
# turn off backlight
$ echo 4 | sudo tee /sys/class/backlight/*/bl_power

# turn on backlight
$ echo 0 | sudo tee /sys/class/backlight/*/bl_power

$ cat /sys/class/backlight/*/brightness
1
```


modetest
--------

A tool for simple driver testing.

Display a [test image](https://commons.wikimedia.org/wiki/File:SMPTE_Color_Bars.svg):
```
$ modetest -M panel-mipi-dbi -s 31:320x240
setting mode 320x240-60.00Hz on connectors 31, crtc 34
```

See: https://github.com/notro/gud/wiki/Debug#modetest


debugfs
-------

Turn on and off display (pixels):
```
$ echo 28 | sudo tee /sys/kernel/debug/dri/0/command
$ echo 29 | sudo tee /sys/kernel/debug/dri/0/command
```

Dump MIPI DCS commands (if the controller is readable):
```
$ sudo cat /sys/kernel/debug/dri/0/command
04: 000000
06: 00
07: 00
08: 00
09: 94530400
0a: 9c
0b: 28
0c: 05
0d: 00
0e: 00
0f: c0
2e: 0000
3e: 0000
45: 00
52: 00
54: 00
56: 00
5f: 00
a1: 00
a8: 00
```


SPI trace
---------

Event tracing can be used see what's been written to the controller:
```
# enable (use spi_transfer_stop for rx result)
$ echo 1 | sudo tee /sys/kernel/debug/tracing/events/spi/spi_transfer_start/enable

# disable all
$ echo | sudo tee /sys/kernel/debug/tracing/set_event

# start
$ echo 1 | sudo tee /sys/kernel/debug/tracing/tracing_on

# stop
$ echo 0 | sudo tee /sys/kernel/debug/tracing/tracing_on

# view
$ sudo cat /sys/kernel/debug/tracing/trace

# clear
$ echo | sudo tee /sys/kernel/debug/tracing/trace

```
