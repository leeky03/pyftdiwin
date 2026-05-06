# OQT pyftdiwin patches

Base: pyftdiwin / pyftdi 0.54.0

## Why this fork exists

This fork is used with multiple FT2232H devices under the Windows FTDI D2XX driver.
The upstream pyftdiwin D2XX backend may collapse distinct FT2232H devices when
constructing emulated PyUSB bus/address fields from D2XX loc_id.

## Patches

1. `pyftdi/d2xx.py`
   - Use wider D2XX `loc_id` fields for emulated bus/address.
   - Avoid collisions when many FT2232H devices are attached.

2. `pyftdi/usbtools.py`
   - Include serial/product strings in the Windows de-duplication key.
   - Prevent devices with the same VID/PID and similar descriptions from being dropped.

## Notes

Keep the original license and copyright files.
Do not install upstream `pyftdi` or `pyftdiwin` together with this vendored package.