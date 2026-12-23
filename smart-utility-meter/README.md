# Smart Utility Meter · 2011–2012

**Context:** The historical English technical report identifies another researcher as its sole writer. The subsequent Arabic summary identifies Mudher Ahmad as a joint contributor. The archive documents participation in the summary; his precise implementation contribution is not established by that evidence alone.

## Historical engineering
The project explored remote utility metering using Arduino-based device code, wireless ZigBee/XBee communications, a Java interface, database storage and alarm concepts for electricity, water and gas.

## Modern verification · 23 December 2026
The archived thesis appendix contains original meter firmware listing. A private, faithfully transcribed source copy was compiled on a host C++ toolchain against a new Arduino mock; it was tested offline using synthetic inputs.

- 12 functional checks passed.
- 3 historical defects were reproduced: incorrect red LED activation, alarm processing after the first command, and a held acknowledgement clearing an active alarm.
- 0 unexpected test failures.

**Limitations:** This verifies behavior of the archived logic under a host mock only. No physical ADC, ZigBee link, Java GUI, database, utility installation, calibration or safety certification was verified. The historical report is a source reference rather than a claim of Mudher's individual code authorship. Original files are held privately.
