# CloudnePy TODO list

These could be turned into issues at some point..

- LWC error needs to be verified. Values are missing for extended clouds.
- LWP units need to be harmonized. The HATPRO and categorize file have g/m2 but lwc file and plots have kg/m2.
- Standard names missing from all files. Should add to metadata.
- sigma_v calculation should be done in polar coordinates.
- Liquid layer detection with Vaisala ceilometers in case of fog should be fixed. If the lowest value is very high (this sometimes happens in fog), the peak detection method does not work.
- Molecular scattering detection is not implemented. It is important with Raman lidars.
