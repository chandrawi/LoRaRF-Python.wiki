<!-- PROJECT SHIELDS -->
[![GitHub issues](https://img.shields.io/github/issues/chandrawi/LoRaRF-Python)](https://github.com/chandrawi/LoRaRF-Python/issues)
[![GitHub forks](https://img.shields.io/github/forks/chandrawi/LoRaRF-Python)](https://github.com/chandrawi/LoRaRF-Python/network)
[![GitHub stars](https://img.shields.io/github/stars/chandrawi/LoRaRF-Python)](https://github.com/chandrawi/LoRaRF-Python/stargazers)
[![PyPI - Downloads](https://img.shields.io/pypi/dm/LoRaRF)](https://pypi.org/project/LoRaRF/)
[![PyPI](https://img.shields.io/pypi/v/LoRaRF)](https://pypi.org/project/LoRaRF/)
[![GitHub license](https://img.shields.io/github/license/chandrawi/LoRaRF-Python)](https://github.com/chandrawi/LoRaRF-Python/blob/main/LICENSE)

# LoRa-RF Python

## Introduction

LoRa-RF Python is a library for basic transmitting and receiving data using LoRa module with Semtech SX126x series or LLCC68. The library works by interfacing SPI port and some GPIO pins under linux kernel. Support configuring frequency, modulation parameter, transmit power, receive gain and other RF parameters on both LoRa and FSK modulation also support handling transmit and receive using interrupt signal.

## Hardware Compatibility

Theoritically all LoRa modules using SX126x series (SX1261, SX1262, SX1268) or LLCC68 will compatible using this library. Some LoRa module which already tested and confirmed compatible are:
* Ebyte: E22-400M22S, E22-900M22S, E22-400M30S, E22-900M30S

Currently only Raspberry pi zero, zero W, 3A, 3B, 3B+, 4A, and 4B supported as host controller. Support for other single board computer will be added in the future. The Linux distro already tested using this library are:
* Raspberry pi OS
* Ubuntu Core 32-bit

In order to connect to a LoRa module, SPI port must be enabled. For Raspberry pi OS, this is done by set SPI interface enable using raspi-config or edit `/boot/config.txt` by adding following line.
```txt
dtparam=spi=on
```

## Installation

### Using pip

Using terminal run following command.
```sh
pip3 install LoRaRF
```

### Using Git and Build Package

To using latest update of the library, you can clone then build python package manually. Using this method require setuptools and wheel module.
```sh
git clone https://github.com/chandrawi/LoRaRF-Python.git
cd LoRaRF-Python
python3 setup.py bdist_wheel
pip3 install dist/LoRaRF-1.3.0-py3-none-any.whl
```
