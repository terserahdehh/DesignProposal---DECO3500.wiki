<p align="center">
  <img src="https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/promotional-materials/images/pulseband-banner.svg" alt="PulseBand — Stay connected. Feel the moment. Team 16, DECO3500, 2026." width="100%">
</p>

# PulseBand

**Your people. Always within reach.** A social wearable concept that helps friends communicate, reconnect and stay aware of each other at concerts and music festivals, without constantly checking their phones.

**[Explore the promotional website ↗](https://deco-3500-website-promo.vercel.app/)** · [Try the web prototype](https://pulseband-steel.vercel.app/) · [Physical-band companion](https://pulseband-steel.vercel.app/phone) · [Repository README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md)

<p align="center">
  <img src="https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/promotional-materials/images/pulseband-pair.png" alt="PulseBand pair visual from the promotional website, showing Nayaka and Syifa connected" width="620">
</p>

## Built for the moments when staying connected gets hard

Loud music makes conversation difficult. Moving crowds separate friends. Weak reception delays messages. PulseBand focuses on brief wrist interactions that help people communicate and return attention to the performance.

| Find Friend | Quick Signals | SOS |
| --- | --- | --- |
| Directional and proximity cues for reconnection | Prepared updates such as Toilet, Taking a Break, Going Home and I'm Safe | A deliberate urgent alert to a connected friend |

**Select → Follow → Get closer → Reconnect.** Prepare messages on the companion page before the event.

## Watch, read and explore

| Promotional video · 0:59 | Usability testing · 1:15 |
| --- | --- |
| [![PulseBand promotional video preview](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/promotional-materials/previews/promo-video.jpg)](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/pulseband-promo.mp4) | [![PulseBand usability-testing video preview](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/promotional-materials/previews/usability-video.jpg)](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) |
| [Watch on the website](https://deco-3500-website-promo.vercel.app/#videos) · [Open MP4 on GitHub](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/pulseband-promo.mp4) | [Watch on the website](https://deco-3500-website-promo.vercel.app/#testing) · [Open MP4 on GitHub](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) |

**[Read the usability-testing transcript (PDF)](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf)** · 3 pages

**[Read the A2 poster PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf)** · **[Read the brochure PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-brochure.pdf)** · [See every preview and download](Promotional-Materials)

All four supplied files are stored in the repository's [promotional-materials folder](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/README.md). The [main README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md) also displays the poster, both brochure pages and video thumbnails.

## Research interviews

**[Read all interview transcripts (PDF)](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf)** · 5 interviews · 26 pages

The combined document contains Interviews 1 and 2 conducted by Amy, Interview 3 by Serafina, Interview 4 by Nayaka and Interview 5 by Syifa. [[Research and Insights]] connects these accounts to the design findings.

### Google Forms survey evidence

The [original survey screenshot](Research-and-Insights#google-forms-survey-evidence) is available in [[Research and Insights]]. It shows **27 responses**, with **48.1%** selecting locating or reuniting with friends and **29.6%** selecting communicating with friends as their greatest difficulty.

## Design journey

| Page | What you will find |
| --- | --- |
| [[Design Process Overview]] | Opportunity, evidence, evolution, design decisions and contributions |
| [[Research and Insights]] | Interview and evaluation synthesis with source evidence |
| [[Experience Requirements]] | Research translated into requirements and priorities |
| [[Prototype and Usage Guide]] | Setup, multi-user demonstrations and implemented scope |
| [[Evaluation and Iteration]] | Five-participant testing summary, earlier evaluations and engineering checks |
| [[Promotional Materials]] | Website, videos, poster, brochure and previews |
| [[Ethical Considerations]] | Location, consent, inclusion, safety and research data |
| [[Standup and Progress Records]] | Dated evidence snapshots and genuine meeting records |
| [[Tradeshow and Submission]] | Visitor interaction, pitch and submission preparation |

## Prototype scope

The physical proof of concept connects two configured ESP32 bands, **Nayaka and Syifa**, for direct messages, saved presets and incoming popups. Physical direction is an approximate north-referenced bearing from two independently shared phone locations. The bands have no GPS, magnetometer or attached vibration motor. The original web simulator's group delivery, proximity and direction are simulated; its separate WebRTC and Bluetooth panels demonstrate real transports.

The current physical SOS uses **three separate OK confirmations** and sends to the paired friend. See [[Prototype and Usage Guide]] for the behaviour of each version and [the hardware quick start](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/QUICK_START.md) for the physical setup.

## Team 16

**DECO3500 · Social & Mobile Computing · The University of Queensland · 2026**

- Andhika Nayaka Arya Wibowo
- Serafina
- Syifa Ananda Widyati
- Nguyen Minh Thao Vy

*Updated 19 October 2026 with the supplied promotional materials. Assessment preparation and remaining evidence tasks are tracked in [[Tradeshow and Submission]].*
