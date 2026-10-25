[[Home]] · [[Design Process Overview]] · [[Experience Requirements]] · [[Evaluation and Iteration]]

## Purpose and framework

We want PulseBand to help friends stay connected without making anyone feel they have to be tracked. The design also needs to be clear about its limits: an approximate arrow is not a safe walking route, and an SOS to a friend does not contact emergency services.

For this analysis, we use the **Ethical Disclaimer** tool from [Ethics for Designers](https://www.ethicsfordesigners.com/ethical-disclaimer). It helps us look at the context, who could be affected, what might go wrong and our responsibilities as designers.

Loke and Matthews' (2020) *Scaffolding of Interaction Design Education Towards Ethical Design Thinking* treats ethics and values as part of interaction design education. Its [published abstract](https://doi.org/10.1007/978-981-15-5780-4_8) supports integrating value-sensitive reflection into design. We use the Ethical Disclaimer to structure our analysis of stakeholders, risks and design responsibilities.

## 1. Current situation

Friends at loud, crowded events coordinate using gestures, group chats, landmarks and agreed checkpoints. Interviewees describe delayed messages, difficulty hearing calls and uneven coordination responsibilities. Separation may be intentional and enjoyable; constant physical togetherness is not the design goal. The wearable is optional support for occasional communication and reconnection.

The implemented hardware is one fixed two-band pair. Phone location is required for guidance; the boards have no GPS, magnetometer or vibration motor. Location can be inaccurate or suspended by the browser. Messages need powered bands within ESP-NOW range. These conditions affect what a wearer may reasonably trust.

## 2. Who could be affected

| Stakeholder | Benefit or interest | Potential burden or harm |
| --- | --- | --- |
| Wearer sending messages or location | Fast communication and reconnection | Loss of privacy, setup burden, misleading delivery or guidance |
| Friend receiving a signal | Awareness and ability to coordinate | Ambiguous intentions, pressure to respond, anxiety from false alerts |
| Attendees with different sensory/motor needs | Alternative visual/tactile channels | Unreadable colours, small controls, uncomfortable vibration or inaccessible gestures |
| Other attendees and bystanders | Less phone obstruction | Collisions or disruption from screen-focused movement |
| Venue staff and emergency responders | Clear escalation expectations | Assumed responsibility for an alert they never receive |
| Research participants | Influence the design voluntarily | Exposure of identity, recordings or sensitive disclosures |
| Team, teaching staff and future maintainers | Understandable evidence and implementation | Unsupported claims, exposed keys or incomplete evidence |
| Venue operators and the environment | Reusable optional devices | Cost, maintenance, battery handling and electronic waste |

## 3. What we want the design to support

Our aim is to keep messages quick, make location uncertainty visible and let people choose when to share. Typing happens on the companion page so the wrist interaction can stay short. People should be able to take a break or do something separately without feeling they are letting the group down.

Our prototype should let visitors distinguish demonstration effects from real communication. Device acknowledgement must not be described as a wearer reading or agreeing with a message. Neither simulated nor physical SOS should imply staff or emergency-service integration.

## 4. Risks and design responses

| Situation | Current protection evidenced in code | Remaining design responsibility |
| --- | --- | --- |
| A friend expects continuous tracking or finds someone without their awareness | /phone sharing starts explicitly; Stop sharing requests clearing; fixes expire | Implement visible per-search consent or event permissions, a watch privacy mode and a clear end to finding |
| An inaccurate arrow sends a wearer toward a barrier or crowd | Approximate north-up label; quality/expiry checks suppress unusable guidance | Explain direct bearing versus route, test orientation and safe-path interpretation, avoid precision claims |
| A sent state creates false reassurance | ESP-NOW/WebRTC application acknowledgements and unconfirmed states | Explain device receipt; evaluate structured human replies; show destination clearly |
| An accidental SOS creates distress, or a wearer assumes help is dispatched | Three distinct confirmations and cancellation; peer-only prototype scope | Test ease during distress and motor limitations; state staff are not contacted; compare alternatives |
| Colour or tactile feedback excludes an attendee | Sender names/text; web haptics on/off and reduced-motion handling | Test readability/contrast and colour differences; if adding physical haptics, provide intensity and off controls |
| Attention moves from surroundings to the display | Short messages and a small set of controls | Observe glances, require stationary checking in tests and avoid unsafe walking tasks |
| Pairing identity is mistaken for authentication | Companion verifies the configured hardware owner; fixed encrypted ESP-NOW pair | Self-selected browser names are unauthenticated; secure group membership is unimplemented |
| Location persists unexpectedly after connection changes | Browser updates stop; firmware fixes expire and are not stored in flash | Explain that switching/disconnection does not confirm immediate clearing; verify Stop sharing acknowledgement |
| Private research or credentials are exposed with a public repository | Research index already warns about de-identification; pairing key is ignored | Review raw documents, recordings, logs and Git history before public release; obtain appropriate publication consent |
| Devices are uncomfortable, costly or discarded after one event | Small wearable concept; reuse was raised in interview research | Test fit, consider loan/return/reuse and accessible alternatives; do not claim these logistics are implemented |

## 5. Responsibilities and boundaries

**Our responsibility as a team** is to explain what works, make errors understandable and give users control over sharing and cancellation. We also need to describe our tests accurately and protect participant information. The technical limits matter because people may act on what the screen tells them.

**Shared responsibilities** include agreeing a checkpoint and interpreting a message together. Users should be able to decide whether to move, wait or decline. Venue staff retain their existing roles; a peer alert does not delegate a response to them. We should design clear expectations rather than shift every burden to a main group organiser.

**Some conditions are outside our control**, including phone location accuracy, radio interference, the browser pausing updates and barriers at the venue. The interface needs to make problems visible so friends can fall back on a meeting point or another way to contact each other.

## Location and stored data

The companion page sends a selected device's coordinates only after a user starts sharing. Automatic mode requests new fixes every 20 seconds while available. Both bands need independent fresh fixes; firmware expires locations after 60 seconds. Stop sharing ends browser acquisition and requests firmware clearing. If clearing is unconfirmed, the interface reports it rather than claiming removal. Switching wearer or transport and disconnecting stops updates; an existing band fix can remain until expiry.

Band presets are stored in flash; companion lists persist separately per owner in browser storage. Web identities and nicknames also persist locally. These are different from transient location. Do not use sensitive personal information as demonstration message text. Pairing codes contain connection metadata and self-selected names and should be exchanged only with the intended browser peer. A production design would need authenticated membership and an explicit, reviewed data policy.

## Research and public documentation

The source interviews include consent to recording and university-project use, but that does not by itself establish consent to identifiable public publication. This wiki uses participant codes and summarises findings. The [combined interview PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf) and retained evaluation document contain participant details, so publication raises privacy and consent considerations beyond participation in the study. Recordings, precise test locations, private credentials and raw Bluetooth/session logs should not be included in public artefacts.

For further evaluation, explain purpose, procedures, recording, data access and withdrawal before obtaining consent. Use a safe setting, comfortable sound levels and voluntary sharing. A participant should be able to decline location or SOS tasks without penalty. Store raw notes within the agreed access scope; publish de-identified results and clearly state limitations. Avoid portraying one person's sensory preferences as representative of a whole community.

## Current ethical limitations

Location accuracy and radio range depend on the surrounding conditions. Per-search consent and structured wearer replies are not implemented, and device acknowledgement cannot confirm that a person has read a message. The physical bands provide no vibration feedback or emergency-service connection. These limitations affect safety, inclusion and user expectations during a demonstration or later deployment.

## References

- Ethics for Designers. *Ethical Disclaimer*. https://www.ethicsfordesigners.com/ethical-disclaimer
- Loke, L., & Matthews, B. (2020). *Scaffolding of Interaction Design Education Towards Ethical Design Thinking*. In G. Melles (Ed.), *Design Thinking in Higher Education*, pp. 165–181. https://doi.org/10.1007/978-981-15-5780-4_8
- [Amy's evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Evaluation_Amy.docx), [research index](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/README.md), [current firmware](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/src/main.cpp), [companion screen](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/prototype/screens/PhoneScreen.js) and [physical audit](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md).

*This analysis describes prototype responsibilities and limitations. It does not establish formal ethics approval or production readiness.*
