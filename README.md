# About
This repository contains ESPhome component for accessing sdcard over sdmmc protocol. 
sdmmc protocol implemented on ESP32 or ESP32s.

# Install
Just add in yours esphome config file next lines:

```yaml

external_components:
  - source: github://pr#11390
    components: [storage]
    refresh: 1h
  - source: github://abel-msk/sdmmc
    components: [ sdmmc ]

```

# Sdmmc

## Base sdmmc Configuration

Sdmmc component is my simple implementation of storage component. Used for access file system on sdcard.
Component get access to file and directoryes manipulations and fire read and wtite operations.
It can be used independently of local_image for you own projects.
sdmmc uses FATLib for filesystems and MMC card inetrface implemented on ESP32 series soc.

```yaml
sdmmc:
  id: storage_1
  cmd_pin: GPIO12
  clk_pin: GPIO13
  mode_1bit: true
  data0_pin: GPIO16

```

**Configuration variables:**

- **id** (**Required**, [ID](https://esphome.io/guides/configuration-types/#id))): The ID with which you will be able to storage acces later in your code.
- **cmd_pin** (**Required** [Pin](https://esphome.io/guides/configuration-types/#pin)): Controll pin  
- **clk_pin** (**Required** [Pin](https://esphome.io/guides/configuration-types/#pin)): Clock rate pin. Requiter PWM ready pin.
- **mode_1bit** (**Required**) Set data bus width. Can bee 1bit witdth (True) or 4Bit width (False).
- **data0_pin** (**Required** [Pin](https://esphome.io/guides/configuration-types/#pin)): Bud bit 0  
- **data1_pin** (**Optional** [Pin](https://esphome.io/guides/configuration-types/#pin)): Bud bit 1  used if mode_1bit set to `False`
- **data2_pin** (**Optional** [Pin](https://esphome.io/guides/configuration-types/#pin)): Bud bit 2  used if mode_1bit set to `False`
- **data3_pin** (**Optional** [Pin](https://esphome.io/guides/configuration-types/#pin)): Bud bit 3  used if mode_1bit set to `False`


Of cource You can create you own imoplementation os storage access  for local_image component.
All you need in this way is to inherit yours class from FileProvider calss inside storage.

Storage and FileProvider interface for study is available [here](https://github.com/abel-msk/esphome/blob/storage/esphome/components/storage/file_provider.h)
