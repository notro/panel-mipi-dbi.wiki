The panel-mipi-dbi Linux display driver works with all displays that have a MIPI DBI compatible controller and use the SPI interface.

- Device Tree binding: [display/panel/panel-mipi-dbi-spi.yaml](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/display/panel/panel-mipi-dbi-spi.yaml)
- Kconfig: DRM_PANEL_MIPI_DBI
- Driver: [drivers/gpu/drm/tiny/panel-mipi-dbi.c](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/tiny/panel-mipi-dbi.c)

It will be available in Linux 5.18.

Displays with MIPI DBI compaptible controllers can be recognised in their use of MIPI DCS commands.

Here's a few common commands:
```
# configuration
0x11 - Exit sleep mode
0x29 - Set display on
0x36 - Set address mode: 1 parameter
0x3A - Set pixel format: 1 parameter

# set window for pixel buffer transfer
0x2A - Set column address (y): 4 parameters
0x2B - Set row address (x): 4 parameters
0x2C - Set memory start

```

# Raspberry Pi

The driver has been backported to [rpi-5.15.y](https://github.com/raspberrypi/linux/pull/4954) with an accompanying [Device Tree overlay](https://github.com/raspberrypi/linux/blob/rpi-5.15.y/arch/arm/boot/dts/overlays/mipi-dbi-spi-overlay.dts).

The sainsmart18 DT example below can be replaced using that overlay like this:
```
dtoverlay=mipi-dbi-spi,spi0-0,speed=40000000
dtparam=width=160,height=128,width-mm=35,height-mm=28
dtparam=reset-gpio=25,dc-gpio=24
dtparam=write-only

```

The default firmware file for the initialisation commands is ```/lib/firmware/panel.bin```.

If you don't get the expected frames per second: [Pi4 SPI clock running at half speed or is mainline at double speed?](https://github.com/raspberrypi/linux/issues/4929)


# Example configuration for a Sainsmart 1.8 display:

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

# Controller reset

When the display pipeline is [enabled](https://elixir.bootlin.com/linux/v5.18-rc1/C/ident/panel_mipi_dbi_enable) the driver first checks if the controller has display output turned on. If it is on nothing more is done.

If display output can not be determined to be on the following happens:
- If the reset gpio is specified, do a hardware reset.
- Next send the SOFT reset command
- If we did a hw reset wait ~10ms, else wait 120ms
- Execute commands form the firmware file

Ref: [mipi_dbi_poweron_conditional_reset()](https://elixir.bootlin.com/linux/v5.18-rc1/C/ident/mipi_dbi_poweron_conditional_reset)

# History

- [Simplify the use of SPI displays now that fbtft_device is gone](https://github.com/raspberrypi/linux/issues/4659)
- [Re: [PATCH 0/6] drm/tiny/st7735r: Match up with staging/fbtft driver](https://lore.kernel.org/dri-devel/20211129093946.xhp22mvdut3m67sc@houat/)
- [[PATCH 0/3] drm/panel: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220123172520.48741-1-noralf@tronnes.org/T/)
- [[PATCH v2 0/3] drm/panel: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220125175700.37408-1-noralf@tronnes.org/T/)
- [[PATCH v3 0/3] drm/panel: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220211130434.20732-1-noralf@tronnes.org/T/)
- [[PATCH v4 0/3] drm/tiny: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220218151110.11316-1-noralf@tronnes.org/T/)
- [[PATCH v5 0/5] drm/tiny: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220224152708.14459-1-noralf@tronnes.org/T/)
- [[PATCH v6 0/5] drm/tiny: Add MIPI DBI compatible SPI driver](https://lore.kernel.org/dri-devel/20220227124713.39766-1-noralf@tronnes.org/T/)
