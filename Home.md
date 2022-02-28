The panel-mipi-dbi Linux display driver works with all displays that have a MIPI DBI compatible controller and use the SPI interface.

- Device Tree binding: [display/panel/panel-mipi-dbi-spi.yaml](https://cgit.freedesktop.org/drm/drm-misc/tree/Documentation/devicetree/bindings/display/panel/panel-mipi-dbi-spi.yaml)
- Kconfig: DRM_PANEL_MIPI_DBI
- Driver: [drivers/gpu/drm/tiny/panel-mipi-dbi.c](https://cgit.freedesktop.org/drm/drm-misc/tree/drivers/gpu/drm/tiny/panel-mipi-dbi.c)

It will be avalable in Linux 5.19.

### Example configuration for a Sainsmart 1.8 display:

Device Tree node:
```
sainsmart18@0 {
	compatible = "sainsmart18", "panel-mipi-dbi-spi";

	spi-max-frequency = <40000000>;
	reg = <0>;

	width-mm = <35>;
	height-mm = <28>;

	reset-gpios = <&gpio 25 0>;
	dc-gpios = <&gpio 24 0>;
	write-only;

	panel-timing {
		hactive = <160>;
		vactive = <128>;
		hback-porch = <0>;
		vback-porch = <0>;

		clock-frequency = <0>;
		hfront-porch = <0>;
		hsync-len = <0>;
		vfront-porch = <0>;
		vsync-len = <0>;
	};
};
```

Commands file: sainsmart18.txt
```
command 0x11 # exit sleep mode
delay 120

command 0xB1 0x01 0x2C 0x2D # FRMCTR1
command 0xB4 0x07           # INVCTR
command 0xC0 0xA2 0x02 0x84 # PWCTR1
command 0xC1 0xC5           # PWCTR2
command 0xC2 0x0A 0x00      # PWCTR3
command 0xC5 0x0E           # VMCTR1

command 0x3A 0x05 # pixel format RGB565
command 0x36 0xA0 # address mode (madctl)

# gamma
command 0xE0 0x0F 0x1A 0x0F 0x18 0x2F 0x28 0x20 0x22 0x1F 0x1B 0x23 0x37 0x00 0x07 0x02 0x10
command 0xE1 0x0F 0x1B 0x0F 0x17 0x33 0x2C 0x29 0x2E 0x30 0x30 0x39 0x3F 0x00 0x07 0x03 0x10

command 0x29 # display on

```

Use [mipi-dbi-cmd](https://github.com/notro/panel-mipi-dbi/blob/main/mipi-dbi-cmd) to convert and then copy
```
$ mipi-dbi-cmd sainsmart18.bin sainsmart18.txt
$ sudo cp sainsmart18.bin /lib/firmware
```

Parse firmware file:
```
$ mipi-dbi-cmd /lib/firmware/sainsmart18.bin
command 0x11
delay 120
command 0xb1 0x01 0x2c 0x2d
command 0xb4 0x07
command 0xc0 0xa2 0x02 0x84
command 0xc1 0xc5
command 0xc2 0x0a 0x00
command 0xc5 0x0e
command 0x3a 0x05
command 0x36 0xa0
command 0xe0 0x0f 0x1a 0x0f 0x18 0x2f 0x28 0x20 0x22 0x1f 0x1b 0x23 0x37 0x00 0x07 0x02 0x10
command 0xe1 0x0f 0x1b 0x0f 0x17 0x33 0x2c 0x29 0x2e 0x30 0x30 0x39 0x3f 0x00 0x07 0x03 0x10
command 0x29

```

### FBTFT

panel-mipi-dbi can replace the SPI interface support in these drivers:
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

Note that the MIPI DBI parallel interface supported by fbtft does not
yet exist in DRM ([drm_mipi_dbi](https://elixir.bootlin.com/linux/latest/source/drivers/gpu/drm/drm_mipi_dbi.c)).


### History

- [Simplify the use of SPI displays now that fbtft_device is gone](https://github.com/raspberrypi/linux/issues/4659)
- [Re: [PATCH 0/6] drm/tiny/st7735r: Match up with staging/fbtft driver](https://lore.kernel.org/dri-devel/20211129093946.xhp22mvdut3m67sc@houat/)
- [[PATCH 0/3] drm/panel: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220123172520.48741-1-noralf@tronnes.org/T/)
- [[PATCH v2 0/3] drm/panel: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220125175700.37408-1-noralf@tronnes.org/T/)
- [[PATCH v3 0/3] drm/panel: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220211130434.20732-1-noralf@tronnes.org/T/)
- [[PATCH v4 0/3] drm/tiny: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220218151110.11316-1-noralf@tronnes.org/T/)
- [[PATCH v5 0/5] drm/tiny: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220224152708.14459-1-noralf@tronnes.org/T/)
- [[PATCH v6 0/5] drm/tiny: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220227124713.39766-1-noralf@tronnes.org/T/)
