# Smart House · Server communication and embedded system device (2011)

**Context:** Collaborative degree project, Kristianstad University. Mudher Ahmad is a named co-author on the recovered 2011 report. No claim is made of sole authorship or a separately verified degree award.

## Historical engineering
The project explored Java EE services, an EJB/JPA data layer, web interfaces, MySQL and Arduino serial communication to monitor and control multiple embedded devices. The recovered archive contains original Java and Arduino source. Its design addressed device assignment, sensor reading and simple actuator controls.

## Modern verification · 23 December 2026
Two recovered Arduino sketches were compiled unchanged as C++ against an isolated, newly written mock for serial, ADC and digital I/O. Tests used synthetic inputs and did not connect to old network endpoints or hardware.

| Component | Result |
|---|---|
| Web-service device sketch | 13/13 checks passed |
| Smart House device sketch | 9/11 checks passed; 2 historical defects reproduced |

The checks covered serial commands, sensor responses and simulated fan/light/door behavior. One energy-reading path returned zero and the door buzzer did not clear on a high input; these are restoration findings, not concealed failures.

**Limitations:** No physical Arduino, real electricity meter, legacy Java EE server, actual sensor network or live deployment was re-tested. Host-side mock compilation is not an Arduino firmware upload. Original source and report are kept privately; this is a newly written retrospective.
