# CloudnePy TODO list

These could be turned into issues at some point..

- How to include site/instrument metadata, e.g. location, site name, latitude, longitude, (processing) institution, etc.
- IWC error contains masked values that are not in IWC
- LWC error needs to be verified.
- LWP units need to be harmonized. The HATPRO and categorize file have g/m2 but lwc file and plots have kg/m2.
- Drizzle product started but not ready.
- Standard names missing from all files. Should add to metadata.
- sigma_v calculation should be done in polar coordinates.
- Liquid layer detection with Vaisala ceilometers in case of fog should be fixed. If the lowest value is very high (this sometimes happens in fog). The peak detection method does not work.
