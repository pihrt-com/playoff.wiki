# USB, displays and PROMO

## Independent devices

Playoff manages up to five optional devices: the `GATE` timing gate, seven-segment panels `ID1` and `ID2`, and matrix panels `ID3` and `ID4`. Each device has its own COM port; Do not use is stored as an empty port. One active COM port cannot be assigned to multiple devices.

## Display content

Every panel stores a separate content choice for PLAYOFF and LAPS. Content can be countdown, lane A/B time or team A/B with participant. Matrix panels also support countdown on the left with lane A or B time on the right, and `FIX:` mode where the team label remains fixed while the participant name scrolls on the right.

## Speed and communication

Each panel has its own `SPD:` value; the default is 250 ms for seven-segment and 65 ms for matrix panels. Latest-value sending coalesces obsolete live times so the queue cannot grow without bound. Pending `OK` replies are drained before another command, and failure of one panel must not close the others.

## State and recovery

A red indicator means an error or missing port, yellow means a recovery attempt is active, and green requires confirmed `CLS`, speed, current content and PONG. When a panel returns, only that ID is restored. When the gate returns, Playoff reopens the port, restarts reading, sends `sync` and the active `mode_playoff` or `mode_laps`; green appears only after the matching `ready_*` reply.

## TEST, RESET and PING

The USB dialog provides TEST and RESET for every ID and an independent GATE reset. TEST runs outside the UI thread and verifies PING/PONG. A panel reset does not affect the gate or other panels; a GATE reset does not close panel ports. Results and technical errors are recorded in Debug.

## PROMO

Promotional text is available only while timing is idle. It supports application-managed circular rotation, firmware scrolling through `SCR`, and static `TXT`. Text is limited to 79 basic characters without diacritics and speed corresponds to 1–20 characters per second. START or a confirmed PLAYOFF/LAPS mode change stops PROMO and restores normal content and the individual speed of every panel.
