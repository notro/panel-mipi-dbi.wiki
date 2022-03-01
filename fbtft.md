panel-mipi-dbi can replace the SPI interface support in these [fbtft drivers](https://elixir.bootlin.com/linux/latest/source/drivers/staging/fbtft):
```
$ grep -lr MIPI_DCS drivers/staging/fbtft/ | grep -v "-" | uniq | sort
drivers/staging/fbtft/fb_hx8340bn.c
drivers/staging/fbtft/fb_hx8353d.c
drivers/staging/fbtft/fb_hx8357d.c
drivers/staging/fbtft/fb_ili9163.c
drivers/staging/fbtft/fb_ili9340.c
drivers/staging/fbtft/fb_ili9341.c
drivers/staging/fbtft/fb_ili9481.c
drivers/staging/fbtft/fb_ili9486.c
drivers/staging/fbtft/fb_s6d02a1.c
drivers/staging/fbtft/fb_st7735r.c
drivers/staging/fbtft/fb_st7789v.c
drivers/staging/fbtft/fb_tinylcd.c
```

Note that the MIPI DBI parallel interface supported by fbtft does not yet exist in DRM ([drm_mipi_dbi](https://elixir.bootlin.com/linux/latest/source/drivers/gpu/drm/drm_mipi_dbi.c)).


fbtft vs. DRM
-------------

- fbtft turns on the display when the driver is loaded - DRM turns on the display when it's first used.

- reset-gpios is active high in fbtft and active low in panel-mipi-dbi.

- fbtft has led-gpios for backlight on/off control, panel-mipi-dbi has a backlight DT property (so pwm is supported).

- panel-mipi-dbi runs pixel data at spi-max-frequency and init commands at <=10MHz. This makes it possible to push the envelope without messing up the controller configuration due to command transmission errors.

- panel-mipi-dbi supports panels placed at an offset in controller RAM - fbtft can only do this with hardcoded offsets in the driver.

- DRM updates the display when userspace asks for it - fbtft does it at a fixed interval (fps parameter) after video memory has been written to.

- fbtft only supports full width partial display updates - DRM doesn't have this restriction.

- DRM supports double-buffering/page-flips.

- DRM supports rendering on a GPU and scanout on the display (PRIME).

DRM has [fbdev emulation](https://elixir.bootlin.com/linux/latest/C/ident/drm_fbdev_generic_setup) support which makes it behave like the fbtft drivers.
