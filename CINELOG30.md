# Cinelog30 V3 – branch `cinelog30`

Official Betaflight release + commits for the GEPRC Cinelog30 V3
(target GEPRC_F722_AIO, MicoAir MTF-02P optical flow + rangefinder):

- CRSF telemetry frame 0x24 (provisional): height above ground, optical flow quality and rate, position source flags
- OSD element `osd_pos_source_pos` (G+F / FLOW / GPS / POS --)
- OSD rangefinder height in metres with an up/down arrow icon

The GitHub Actions workflow **Cinelog30 firmware** builds the hex on every push and
publishes it under Releases. Its `sync` job rebases the commits onto each new stable
Betaflight release (branch `cinelog30-<version>`) and opens an issue.

Config, docs and the radio script: https://github.com/Solimatorko/cinelog30-v3
