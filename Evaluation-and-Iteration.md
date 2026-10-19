[[Home]] · [[Research and Insights]] · [[Experience Requirements]] · [[Ethical Considerations]]

## What has been evaluated

User evaluation and engineering verification answer different questions. A reliable transport does not prove that recipients understand a message, and a clearly understood mock-up does not prove hardware reliability.

| Activity | Evidence | What it can establish | Limit |
| --- | --- | --- | --- |
| Nayaka's early concept feedback | [Usability Test 01](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md) | Relevance, appeal and unclear light metaphor | Narrated phone representation; two apparent respondents; uncertain speaker attribution; no independent task test |
| Amy's proxy walkthrough | [Evaluation_Amy.docx](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Evaluation_Amy.docx) | Expected interaction, recipient ambiguity, coordination, privacy and perceived navigation risk | Two proxy users; screens explained in sequence; not functional hardware evaluation |
| Later friend-finding/proximity testing | [Transcript PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf), [supplied video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4), [poster](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf) and [website](https://deco-3500-website-promo.vercel.app/#testing) | Post-test transcript identifies Participants 1–5; qualitative feedback on direction, brightness and redundant indicators | Post-test discussion and edited video; full task protocol, session date, prototype version and individual task results not supplied |
| Software and production-export checks | [12 October audit](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md) | Implementation and regression behavior under stated test conditions | Browser hardware/location responses in the software run were doubles |
| Physical pair follow-up | Same audit and [hardware guide](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/README.md) | ESP-NOW messages, persistence, acknowledgement, touch and generated display behavior | Location checks used labelled demo coordinates; not crowded-venue or outdoor two-phone GPS validation |

Amy's source describes P1 as a regular concertgoer familiar with smartwatches and P2 as an occasional attendee with less compass experience. The purpose was to explore interpretation, not to establish representative usability scores. No task-completion percentages or averages are invented here.

## Later testing — direction, proximity and simplicity

**[Read the Usability Testing Transcript (PDF)](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf)** · 3 pages

The transcript records a post-test group discussion with speakers labelled **Participants 1–5**. It documents the participants’ feedback and the interviewer’s follow-up questions about direction, light brightness and proximity dots.

The materials supplied on 19 October 2026 provide a later evidence set than the early narrated concept and proxy walkthroughs. The [promotional website](https://deco-3500-website-promo.vercel.app/#testing) reports **five participants** testing friend-finding and proximity interactions. The [edited video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) and [A2 poster](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf) are now stored in the repository.

| Reported observation | Refinement direction |
| --- | --- |
| Directional guidance was useful, but sideways movement could make the cue inconsistent. | Improve direction consistency. |
| Brightness changes were hard to notice. | Make proximity feedback more noticeable; faster blinking when closer was suggested. |
| The four proximity dots were unclear and redundant. | Remove unnecessary indicators and simplify the display. |

These are qualitative findings and reported design directions, rather than measured success rates or proof that each change is implemented in current firmware. The transcript provides the post-test discussion; the full task protocol, testing date, independent task records, outdoor two-phone GPS validation and crowded-venue positioning checks are not documented in these materials. See the [sourced testing summary](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-summary.md) for the evidence boundaries.

## Consolidated findings and iteration

| Finding | Design consequence | Current response | Remaining work |
| --- | --- | --- | --- |
| Lights were not self-explanatory | Do not rely on an unlabeled glow | Named/colour-labelled friend selection; central arrow and physical quarter-ring | Test cue interpretation without explanation, including colour-vision differences |
| Short wearable messages felt useful | Keep essential interactions quick | Saved presets; short menu; companion editing | Measure interaction effort in a realistic two-person task |
| “Taking a break” leaves the response unclear | Communicate intention as well as status | Custom presets can express a plan | Structured replies such as waiting/coming remain unimplemented |
| Recipients and delivery were unclear | Show destination and distinguish outcomes | Physical confirmation names peer; application/band acknowledgement | Test whether users confuse receipt with human attention; add explicit wearer replies if justified |
| Finding someone requires reciprocal coordination | Both people need roles and choice | Peer messages can communicate plans manually | Find requests, acceptance/refusal and agreed move/wait state pending |
| Exact distance/arrow implies accuracy and a route | Expose approximation and uncertainty | North-up label, approximate distance, reported quality and suppression | Evaluate orientation, safe-route interpretation and real phone accuracy |
| Continuous checking may distract while walking | Encourage short stationary glances | Simple wearable screens and complementary ring | Observe glance behavior; physical haptic orientation cues are unavailable |
| SOS confirmation prevents accidents but may be slow | Balance intent and ease during distress | Three distinct OK confirmations; cancellation | Compare confirmation gestures and accessible use with one hand |
| Location sharing can create pressure to be trackable | Give visible control and temporary use | Explicit start/stop; expiry; no firmware location persistence | Per-search consent, watch privacy mode and session ending still pending |
| Rotary and touch controls have different risks | Compare real interaction rather than preference alone | Current implemented pair uses LCD touch controls | No rotary-versus-touch comparison established |

These are research-to-design relationships. A current feature matching an earlier recommendation is not proof that every subsequent engineering change was caused by that evaluation.

## Engineering changes and verification evidence

The October audit reports corrections to stale Bluetooth guidance, repeated popup sequences, location input validation, location updates after disconnection, conflicting owner identity and the deployed /phone route. The physical follow-up found unwanted touch actions from raw contact reports; the firmware now dispatches completed SingleClick release gestures and de-duplicates them. The report records confirmed finger response and an unchanged touch count during hands-off expiry testing.

The audit's software section reports **95 Node tests, 25 Python tests and 8 production-export browser tests**, plus native geometry/touch tests and a successful Expo export. Those are that report's counts at that point in development, not a fresh run during wiki creation.

Its physical follow-up reports **7 directional arc checks**, **26 display checks** with 24 framebuffer captures, and the full **13-check USB/ESP-NOW pair run**, including reset persistence, bidirectional messages, SOS and 60-second location expiry. Live companion checks on localhost and Vercel used the physical pair. Earlier browser BLE protocol checks are described in the hardware guide with separate scopes.

The audit identifies reports and screenshots in ignored local hardware/artifacts paths. They are not automatically accessible to teaching staff through GitHub. Publish a de-identified, credential-free selection of actual reports and images before submission; do not treat a README link to an ignored path as attached evidence.

## Proposed next meaningful user evaluation

**Status: proposed follow-up beyond the supplied friend-finding video and post-test transcript.** Recruit two attendees or relevant proxies outside the team and test their interaction together. Obtain consent, explain prototype scope and let them withdraw. Start with a quiet setting; add contextual noise only at a comfortable, participant-agreed level. Use safe stationary or unobstructed movement tasks.

| Task | Observe and record |
| --- | --- |
| Prepare, sync and send “Meet at our checkpoint” | Unassisted success, selection errors, cancellation and expected recipient |
| Receive and interpret the signal | Correct sender and intention; whether recipient knows how to respond |
| Agree who moves and who waits | Explicit coordination, conflicting plans and unresolved assumptions |
| Use Find Direction with separate fresh phones | North-up understanding, uncertainty interpretation and safe-path decisions |
| Encounter expired fixes or offline peer | Recognition, trust and choice of social fallback |
| Stop sharing location | Whether the control is found and the outcome understood |
| Cancel SOS, then intentionally trigger peer SOS | Accidental activation, confirmation effort and belief about staff contact |

Capture task completion, assistance, time, errors, notable hesitations and brief de-identified quotes. Record both sender and recipient interpretations; do not score a message as understood merely because it reached a device. Ask about comfort, visibility, optional sharing and whether setup places work on one person.

After the session, add its actual date, participant codes, prototype version, method, results, analysis, limitations and resulting changes. If a task fails because the prototype lacks consent/reply controls, record that limitation rather than pretending users exercised them. Update the requirements and ethical analysis accordingly.
