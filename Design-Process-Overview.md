[Wiki home](Home) · [[Research and Insights]] · [[Evaluation and Iteration]] · [[Ethical Considerations]]

**Prototype:** [physical-band setup](https://pulseband-steel.vercel.app/phone), [interactive web prototype](https://pulseband-steel.vercel.app/), [development guide](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/docs/DEVELOPMENT.md). **Final materials:** [A2 poster](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf), [brochure](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-brochure.pdf), [both videos and the website](Promotional-Materials).

## Opportunity and intended experience

PulseBand explores group communication and reconnection at concerts and festivals. Friends may separate to buy water, use toilets, take a break or watch different performers. Loud music makes speech and calls difficult, while delayed messages can describe a location that is no longer current. Our opportunity is to make these brief moments of coordination easier through a wearable, allowing attention to return to the performance.

Our research question is: **How might technology help concert and festival attendees stay connected, communicate, and navigate crowded venues without distracting them from the live experience?** The prototype centres on prepared quick messages, visible sender and connection information, and lightweight friend-direction cues. It is a proof of concept, with meaningful interaction and disclosed simulation rather than a finished venue service.

## Research shaped the priorities

[Interviews 1 and 2 in the combined PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf) describe delayed group messages, loud environments and reconnection using landmarks. Participant 1 described being unable to find friends after buying water, while Participant 2 described the extra coordination work carried by a relative. Both wanted short essential communication, control over sharing and fewer interruptions. In Interview 3, Serafina's participant described agreed meeting spots when phone reception failed. These accounts suggest that staying together should not require everyone to remain physically together throughout an event.

Interview 4, conducted by Nayaka, similarly identifies unreliable reception and crowding as central issues. It also cautions against treating hearing needs as uniform: vibration can be useful, uncomfortable or distracting depending on the person. Interview 5, conducted by Syifa, describes separation during entry, delayed WhatsApp messages, loud music and a preference for controllable vibration. The interviews led us to prioritise brief group signals and reconnection over a large entertainment feature set. The research also contains memory-bookmarking and music-haptic ideas; those remain outside the implemented core.

These findings are qualitative, small-sample evidence. They establish design questions and motivations rather than population-wide claims. [[Research and Insights]] links the source files and consolidates their implications.

## From concept to wearable interaction

The early concept used a phone-based representation of a wearable, colour-coded friend indicators and predefined messages. Nayaka's early evaluation supported the appeal of a fast wearable interaction but revealed confusion about whether lights represented orientation, direction or proximity. Amy's scenario walkthrough with two proxy users found the Back, OK and Next sequence understandable, while showing that an exact-looking distance could imply an accuracy or safe route the prototype could not establish.

Our current web interface retains simple navigation, friend names and colour labels. Finding a friend displays a central direction cue alongside lights; simulation controls allow the team to change proximity, direction and availability explicitly. Quick signals include status and intention, such as taking a break or meeting up. Confirmation and result screens make actions visible. A separate red SOS control requires three OK confirmations, with cancellation available.

![Earlier PulseBand concept](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/prototype/static/Initial%20Idea.png)

*Figure 1. Earlier concept asset retained in the repository. The current wearable interface is constructed in code; this asset documents an earlier design stage.*

## Building a meaningful social prototype

The Expo/React Native web prototype first provides a repeatable way to inspect navigation and group scenarios. In [App.js](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/prototype/App.js), local wearer selection, separate transport panels and the simulation reducer keep their roles explicit. The four selectable web identities are local demonstration labels rather than authenticated accounts.

A separate WebRTC panel supports real signal exchange between two browser peers through manual invitation and reply codes. This demonstrates actual sender–receiver interaction, but depends on network connectivity. Browser BLE is a client connection to physical hardware; two laptops running web pages cannot discover one another as BLE peripherals. Making that distinction prevented the wearable concept from being presented as an unsupported browser-to-browser Bluetooth system.

The project then developed two physical ESP32-S3 bands, assigned to Nayaka and Syifa. The firmware supports encrypted ESP-NOW messages, incoming popups, recipient confirmation, retries and application acknowledgements. Each band stores custom presets in flash. The companion /phone page lets users add, edit, preview, load and manually sync messages, with success reported after the correct band's acknowledgement. This moves typing and setup away from the wrist interaction.

## Location and implementation learning

The hardware has no GPS or magnetometer. Physical friend guidance therefore uses coordinates supplied separately by each wearer's phone. It calculates approximate separation and bearing from north, with a central arrow and a sender-coloured quarter-ring that brightens with proximity. It does not compensate for wrist rotation. Two bands given one laptop's position cannot locate independently moving wearers.

Current checks suppress guidance for expired, overlapping or otherwise unusable locations. The October audit records fixes for stale direction, repeated message popups, connection handling and unwanted touchscreen actions. Subsequent physical checks confirmed quiet expiry and finger response on both boards. This development illustrates how prototype constraints influence the experience: uncertainty and disconnection must be visible, rather than concealed behind a confident arrow.

## Later friend-finding testing

The supplied final materials, added on 19 October 2026, include a [three-page usability-testing transcript](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf) with speakers labelled Participants 1–5 and a [usability-testing video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4). The [promotional website](https://deco-3500-website-promo.vercel.app/#testing) reports five participants testing friend-finding and proximity interactions. The website and poster report useful directional cues alongside inconsistent sideways movement, subtle brightness changes and unclear four-dot indicators. The resulting design directions are more consistent direction, stronger proximity feedback and less visual clutter.

These are qualitative findings and reported refinement directions. They do not establish which changes are present in a particular firmware build or reliable GPS positioning in a crowd. [[Evaluation and Iteration]] and the [testing summary](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-summary.md) link the evidence and identify the missing method/version context.

## Evaluation and critical reflection

Amy's walkthrough found that sending status information does not by itself coordinate a group. “Taking a break” leaves friends to decide whether to wait, follow or continue. Participants wanted acknowledgements, consent and reciprocal Find Friend responses. Current transport acknowledgements establish receipt by the application or band, not understanding by the wearer. Consent requests, agreed movement/waiting roles and structured one-tap replies remain design opportunities.

Using communication, coordination and cooperation as analytical lenses, PulseBand currently demonstrates communication and awareness most strongly. Reconnection becomes cooperation only when both people interpret the signal and agree how to act. Its location context is also social and physical: a direct bearing is meaningful only when interpreted alongside barriers, crowd conditions and a shared meeting plan.

Engineering tests and physical protocol checks support feasibility, but do not establish successful use in a concert crowd. The next evaluation should involve two users completing messages and reconnection tasks without instruction, explaining uncertainty and stopping location sharing. Outdoor two-phone movement, wrist comfort, visibility, radio range and recipient interpretation remain important checks.

## Contributions and remaining work

Amy conducted Interviews 1 and 2 and the proxy evaluation, created the brochure and video. Serafina conducted Interview 3, created the promotional website and poster with Syifa, and edited the video created by Amy. Nayaka conducted Interview 4, contributed research synthesis and early feedback, and mainly handled hardware, coding, technical integration and deployment. Syifa conducted Interview 5. Serafina and Syifa also helped with hardware and coding. The team coordinated through WhatsApp and in-class discussions; [[Standup and Progress Records]] records the Week 9 feedback, subsequent task division and Week 12 progress.

The final exhibit will let two visitors send and interpret messages, with direction demonstrated only under disclosed location conditions. The final poster, brochure, both videos and promotional website are now attached in [[Promotional Materials]] and the main README. Week 9 and Week 12 progress summaries are recorded in [[Standup and Progress Records]]. Complete evaluation context, selected implementation screenshots and the assessed PDF export remain to be checked. Ethical responsibilities and outstanding consent controls are documented in [[Ethical Considerations]].

## Evidence and references

- [Combined Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf): all five interviews, 26 pages; Amy (Interviews 1 and 2), Serafina (Interview 3), Nayaka (Interview 4), Syifa (Interview 5).
- [Amy's evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Evaluation_Amy.docx) and [Nayaka's early evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md).
- [Hardware audit, 12 October 2026](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md) and [hardware source](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/src/main.cpp).
- Turchet, L., West, T. J., & Wanderley, M. M. *Touching the audience: musical haptic wearables for augmented and participatory live music performances*. DOI: [10.1007/s00779-020-01395-2](https://doi.org/10.1007/s00779-020-01395-2). The [authors' laboratory summary](https://www.idmil.org/publication/touching-the-audience-musical-haptic-wearables-for-augmented-and-participatory-live-music-performances/) reports varying appreciation of vibration and a need for personalisation; this supports treating haptics as optional, not proof of PulseBand's usability.

*Initial synthesis: 13 October 2026. Updated 19 October 2026 with the supplied final materials, later friend-finding testing summary and combined five-interview PDF. This overview includes the team-confirmed contributions and links to the Week 9 and Week 12 progress summaries. Full evaluation session records and tradeshow outcomes should be added when available.*
