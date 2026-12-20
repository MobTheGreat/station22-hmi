# Station 22 Process HMI

A single file, interactive OT (operational technology) human machine interface for a simulated tank, with a built in security operations console that plays one network attack through five stages: normal running, attack, detection, containment, and recovery.

> **This is a cleaned demonstration version of the project. Product and vendor names have been generalized. All data, names, IP addresses, and threat information shown here are randomly generated. Nothing in this repository comes from a real organization, environment, or intelligence source.**

![Full incident demo](screenshots/station22-demo.gif)

## Summary

Industrial control screens are hard to show to a non technical audience, and most training material is static. Many OT protocols, such as Modbus/TCP, have no built in authentication, so a command from the wrong host looks the same to the controller as a command from the real operator. That point is hard to explain with words alone.

This project is a self contained web page that renders a process and instrumentation diagram of a tank, an operator panel (gauge, readouts, demand knob, pump control), a small network map, and a four panel SOC console (alert feed, triage, response, incident timeline). It then runs a scripted story: an unauthorized host forces the inlet valve open, the tank overfills and alarms, a network sensor flags the write by which host sent it, an analyst confirms it, the host is isolated, and control returns.

The result is a working demo that one person can run on a screen or hand to someone as a single file. No server, no accounts, no dependencies.

## Status

Working. It is a scripted demonstration, not a live link to any device. A small JavaScript API (`window.Station22`) is included so the same screen could later be driven by real values.

## The initial ask

Build an interactive HMI that mirrors a hands on OT training kit, so a non technical audience can watch a control process and a matching security incident play out on one screen in about ten minutes.

## Tools used

- HTML, CSS, and JavaScript. No framework and no build step.
- Inline SVG for the process diagram, gauges, and network map.
- MITRE ATT&CK for ICS, used for the attack classification labels.
- Modbus/TCP frame format, used for the example packet decode.
- Python, used only to serve the folder locally for viewing.

## Process flow

```mermaid
flowchart LR
  A[Normal running] --> B[Unauthorized Modbus write]
  B --> C[Tank overfills, HIGH alarm]
  C --> D[Network sensor flags the source host]
  D --> E[Analyst confirms malicious write]
  E --> F[Isolate the host]
  F --> G[Control returns, tank drains]
  G --> H[Incident logged and closed]
  H --> A
```

## Steps taken

1. Built the process diagram first, using ISA style instrument symbols, so the screen reads like a real control drawing.
2. Added the operator panel: a flow gauge, six readout tiles, a draggable demand knob, pump control, and pilot lamps. The process is scripted per state, so values are set by actions instead of a continuous physics loop.
3. Added the five stage SOC layer on top: a stage pipeline, an alert feed, a triage card with the decoded Modbus write, response buttons, and an incident timeline.
4. Added an auto play mode and a plain language narration strip, so the whole story runs hands free with short captions.
5. Tuned the pacing so each on screen message stays long enough to read, and so the tank fill and drain speeds track the demand setting.
6. For this public release, generalized every vendor and model name and replaced all addresses with values from the documentation range (`192.0.2.0/24`).

## Problems found and fixed

- The flow gauge needle did not line up with the number it showed. The cause was the angle math treating the reading against the wrong scale. Fixed by mapping the reading straight to the dial angle.
- The demand knob turned around the wrong point and kept flow on after the pump was stopped. Fixed by setting the rotation origin to the knob center and tying flow to the pump state.
- The tank fill animation paused when the browser tab was in the background. This is normal browser behavior for frame based animation. It runs normally on a visible screen, and screenshots for this repo were pinned to exact values so each one is accurate.

## Screenshots

**Normal operations.** Only the approved HMI may command the controller.

![Normal operations](screenshots/01-normal.png)

**Attack detected.** An unauthorized host forced the inlet valve open. The tank overfills, the HIGH alarm fires, and the SOC console shows the malicious control write with its source host, MITRE ATT&CK labels, and the decoded Modbus packet.

![Attack detected](screenshots/02-detect-alarm.png)

**Contained and recovered.** The unauthorized host is isolated, control returns to the controller, the tank settles back to setpoint, and the incident is logged and closed.

![Contained and recovered](screenshots/03-recover.png)

> **This is a cleaned demonstration version of the project. Product and vendor names have been generalized. All data, names, IP addresses, and threat information shown here are randomly generated. Nothing in this repository comes from a real organization, environment, or intelligence source.**

## How to run it with the sample data

Everything is in `index.html`, and the data is the built in sample data.

Option 1. Double click `index.html` to open it in a browser.

Option 2 (recommended). Serve the folder, then open it. This matches how the screenshots were taken.

```
python -m http.server 8099
```

Then open `http://localhost:8099/index.html`.

To watch the full story, click **Auto-play** in the top bar. To step through it yourself, click **Simulate Cyber-Attack**, then use **Isolate Host** and **Restore Control** in the Respond panel. **Reset Demo** returns it to the start.

## Limits and what could come next

- It is a scripted demonstration. It is not a live simulation and does not connect to a real controller.
- It covers one attack path: an unauthorized write that forces a valve open.
- The frame based tank animation needs a visible tab to run at full speed.
- Next steps could include wiring the `window.Station22` API to a real or simulated controller, adding more attack paths, and extending the existing reduced motion support.
