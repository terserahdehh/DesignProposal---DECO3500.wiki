[[Home]] · [[Research and Insights]] · [[Prototype and Usage Guide]] · [[Evaluation and Iteration]]

## Opportunity

Help friends exchange essential intentions and reconnect during concerts and festivals when speech, phone handling or venue internet are inconvenient, while preserving attention, autonomy and awareness of the physical environment.

This is a **current requirements baseline compiled on 13 October 2026**. It traces available research to the existing prototype and proposed next iteration; it is not evidence that the team recorded these exact requirements in Week 8.

## Evidence to requirements

All interview references use the [combined Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf), containing Interviews 1–4. Interview sources were consolidated on 19 October 2026; the original requirements baseline remains dated above.

| ID | Experience requirement | Evidence | Current status | Acceptance check |
| --- | --- | --- | --- | --- |
| R1 | Send a small set of essential messages without typing on the wrist | Interviews 1, 2 and 4 | Physical presets and confirmation flow implemented; web simulation also available | New user selects and sends a prepared message unassisted |
| R2 | Prepare and personalise messages before the event | Interviews; both early evaluations | /phone supports up to 8 presets, each 40 printable ASCII characters; manual acknowledged sync and flash persistence | Edit on companion page, sync, disconnect, restart band and verify menu content |
| R3 | Make sender and recipient clear | Amy evaluation, finding 4 | Physical confirmation names the paired recipient; incoming popup names sender and uses colour | Both users correctly identify who sent and who receives the message |
| R4 | Distinguish device receipt, unconfirmed delivery and human acknowledgement | Amy evaluation, findings 2–4 | ESP-NOW and WebRTC application acknowledgements; no wearer-read receipt or structured reply flow | Recipient offline produces honest feedback; users understand “Received by band” |
| R5 | Offer simple friend guidance without implying exact location or a safe route | Early light confusion; Amy findings 6–8 | Physical north-up arrow, approximate distance, quarter-ring and quality checks; web direction/proximity simulated | Users explain north-up orientation and choose a safe route independently |
| R6 | Stop displaying confident guidance when location/status is unusable | Amy finding 7; hardware constraints | Freshness and overlapping-fix checks; direction suppressed when stale/uncertain/offline | Expire a fix or disconnect peer; users notice guidance is unavailable |
| R7 | Support voluntary, temporary sharing and reciprocal reconnection | Interviews; Amy findings 5 and 10 | /phone explicit start/stop; fixes expire; per-search consent, privacy mode and waiting replies pending | Users start and stop sharing; later prototype tests refusal, waiting and cancellation |
| R8 | Keep normal interactions brief and easy to recover from | Interviews; early evaluation | Back/OK/Next; cancel and dismiss paths implemented | Unassisted users cancel a message and return from finding without assistance |
| R9 | Use visual information and optional, controllable tactile feedback | Interviews 1, 2 and 4 | Web haptics on/off and reduced-motion handling; physical vibration absent | Text and labels remain understandable without colour or vibration; later haptic intensity tested |
| R10 | Support real interaction between at least two people | Social concept; assignment brief | Two fixed physical peers and separate two-browser WebRTC messaging; four-person simulator | Two participants alternate sender/recipient roles; report exact transport used |
| R11 | Explain connectivity honestly | Reception findings; early evaluation | ESP-NOW for bands; BLE for phone configuration; WebRTC for browsers | Users distinguish band radio range from internet availability and recover after disconnection |
| R12 | Prevent accidental SOS and explain its destination | Amy finding 9 | Three separate OK confirmations and cancellation; peer alert only | Cancel without sending, then intentionally send; recipient identifies peer alert scope |

**Must demonstrate at the exhibit:** R1–R6, R8, R10–R12 within the current scope. R7 and R9 have important unimplemented parts that must remain explicit. Assessment priority does not remove these ethical concerns.

## Core scenarios

1. **Brief separation:** one friend goes for water. They send a prepared status-and-intention message; the other friend identifies the sender and decides whether to wait or continue.
2. **Reconnection:** both wearers supply independent fresh phone locations. One opens Find Direction, checks the north-up bearing while stationary and interprets it alongside venue barriers and an agreed checkpoint.
3. **Unavailable information:** a phone fix expires or a peer disconnects. The wearer recognises uncertainty and uses the agreed meeting plan.
4. **Control and cancellation:** a wearer cancels a message, stops location sharing or cancels SOS. The interface gives understandable feedback.

## Social and location framework

We use communication, coordination and cooperation as design lenses, together with physical location and time:

| Lens | PulseBand application | Design question |
| --- | --- | --- |
| Communication | Prepared messages and sender-labelled incoming cues | Does the recipient understand the sender's intention? |
| Awareness | Peer status, receipt feedback and location freshness | Is the information current and what does it actually establish? |
| Coordination | Choosing a checkpoint, moving or waiting after a signal | Do both users know their roles? |
| Cooperation | Two people act toward reconnection | Can they agree a plan rather than both moving unpredictably? |
| Space | Friends distributed within one venue; obstacles and crowds affect movement | Can an approximate direct bearing be interpreted safely? |
| Time | Short asynchronous signals; near-real-time phone updates with expiry | What happens when a message or position is delayed? |

This table is an explicit analytical mapping for the project, not a claim that the code implements a full location framework. Attach the course's exact framework citation when finalising the theory discussion.

## Scope boundaries

The physical firmware recognises Nayaka and Syifa as one configured pair. Four-person registration, arbitrary friend groups, venue routing, indoor localisation, wrist-relative direction, haptic motors, music synchronisation and emergency-service integration are outside its implemented scope. The web simulator can represent a larger group, but simulated results do not establish group radio performance.

Requirements should be updated after actual user tests. Record the date, evidence, changed requirement and reason in [[Evaluation and Iteration]], with corresponding tasks in GitHub Projects.
