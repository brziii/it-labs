# RF management (RRM) and predictive site survey

## Radio Resource Management

Looked at how the WLC manages RF for a group of APs (an RF group / ESS):

- **DCA (Dynamic Channel Assignment)** picks channels to reduce co-channel interference.
- **TPC (Transmit Power Control)** lowers power where APs hear each other strongly, so cells don't overlap too much.
- **Coverage hole detection** raises power where clients report a weak signal.
- Viewed the global 2.4 GHz and 5 GHz parameters and per-AP channel and power.

**Changing the country code** (the radios have to be off first):

```
config 802.11a disable network
config 802.11b disable network
config country CA
config 802.11a enable network
config 802.11b enable network
save config
```

## Predictive site survey

Designed Wi-Fi for a single-floor office in Acrylic Wi-Fi Heatmaps without walking the site:

1. Imported the floor plan and **calibrated the scale** against a known distance. A wrong scale makes every coverage prediction wrong.
2. Drew the walls with material types (drywall, concrete, glass) so the attenuation is realistic.
3. Placed APs, chose antennas, and built a **channel reuse plan** (1/6/11 on 2.4 GHz, non-overlapping 20/40 MHz channels on 5 GHz).
4. Generated 2.4 GHz and 5 GHz coverage and signal-to-noise heatmaps, moved APs to fix weak spots and too much overlap, and wrote up the design.

## Notes

- Design for 5 GHz first. 2.4 GHz has only three non-overlapping channels, so some 2.4 GHz radios often have to be turned off in dense designs.
- A typical target is about -67 dBm or better for voice and data, with around 20% cell overlap so clients can roam.
