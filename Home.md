# PulseBand

**Find your people. Send a signal. Stay together.**

PulseBand is our DECO3500 Social & Mobile Computing concert wearable proof of concept. It explores how friends can exchange brief messages and reconnect in a loud, crowded venue while reducing repeated phone handling. The core experience is a small wrist display with Back, OK and Next controls, colour cues and a separate SOS control.

## Start here

| Page | What it explains |
| --- | --- |
| [[Design Process Overview]] | The opportunity, evidence, evolution, design decisions and contributions |
| [[Research and Insights]] | Interview and evaluation synthesis with links to source evidence |
| [[Experience Requirements]] | How findings become requirements and what remains to be demonstrated |
| [[Prototype and Usage Guide]] | Code structure, setup, multi-user use and real versus simulated functions |
| [[Evaluation and Iteration]] | Findings, resulting changes, technical checks and the next user evaluation |
| [[Ethical Considerations]] | Ethical Disclaimer analysis of autonomy, location, inclusion, safety and research data |
| [[Stand-up and Progress Records]] | A current evidence-based snapshot and a format for actual meeting records |
| [[Tradeshow and Submission]] | Visitor interaction, pitch draft, poster plan and remaining submission items |

## Prototype and source

- [Physical-band companion page](https://pulseband-steel.vercel.app/phone): configure saved messages and share each wearer's phone location to their own band.
- [Prototype source](https://github.com/terserahdehh/DesignProposal---DECO3500/tree/main/prototype) and [repository README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md): web simulator and separate browser/Bluetooth panels, with startup instructions.
- [Hardware guide](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/README.md), [quick start](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/QUICK_START.md) and [latest physical audit](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md).
- [Research index](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/README.md).
- **Poster and promotional artefacts:** final files and links still need to be added; see [[Tradeshow and Submission]].

## Current scope

The original web wearable supports interactive navigation and simulated group messages, proximity and direction. Its WebRTC panel exchanges real signals between one pair of browsers; its BLE panel connects to one compatible physical peripheral. These panels are separate from the simulator controls.

The physical prototype consists of two configured ESP32 bands, **Nayaka and Syifa**, communicating directly over encrypted ESP-NOW. Custom presets persist on the bands; messages appear as incoming popups with sender colours. Direction is an approximate **bearing from north** calculated from two fresh phone locations. The hardware has no GPS, magnetometer or attached vibration motor. It does not calculate a safe route or correct the arrow for wrist orientation.

## Evidence and submission status

This wiki was assembled on **13 October 2026** from the code and documentation available on the main branch, including the 12 October hardware audit and 13 October location-recovery changes. User research findings are separated from engineering verification. Recommendations are labelled where the current code does not implement them.

The two assessed PDF sections are [[Design Process Overview]] and [[Ethical Considerations]]. The final PDF must be named **TeamName_3DesignPrototype.pdf**, with the team's actual name substituted. The assignment requires an A2 portrait poster, an interactive multi-user Week 12 exhibit, and the repository URL plus PDF by **3pm Monday, Week 13**.

**Completion gaps:** attach the final poster and images, verify the contribution breakdown, enter genuine dated meeting records, complete an unassisted physical user evaluation and an outdoor two-phone location check, and export the final PDF. The repository is currently private; the brief requires a public repository and staff-accessible wiki. Review participant data and credentials before the team changes visibility.
