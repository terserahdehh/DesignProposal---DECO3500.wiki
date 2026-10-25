[[Home]] · [[Experience Requirements]] · [[Evaluation and Iteration]]

## Research question and evidence

**How might technology help concert and festival attendees stay connected, communicate, and navigate crowded venues without distracting them from the live experience?**

The research examines communication, separation, attention and accessibility in concert-going groups. **[Read all interview transcripts in one PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf)**: five interviews across 26 pages. This is the single source for interview transcripts, replacing the earlier individual files.

Participant labels P1–P5 below refer to Participants 1–5 in the combined PDF. Evaluation participant labels belong to separate sessions.

| Evidence | Scope | What it contributes |
| --- | --- | --- |
| [Interview 1 — Amy / P1](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf#page=1), starts on PDF page 1 | Concert attendance, communication and group coordination | Delayed messages, water-buying separation, landmarks, attention and break communication |
| [Interview 2 — Amy / P2](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf#page=6), starts on PDF page 6 | Festival experiences, intentional separation and wearable preferences | Planned separation, unequal coordination work, phone handling and minimal wearable actions |
| [Interview 3 — Serafina / P3](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf#page=11), starts on PDF page 11 | Concert/festival experiences, reception, staying together and venue information | Agreed meeting spots, difficult communication without signal, and brief access to useful event information |
| [Interview 4 — Nayaka / P4](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf#page=18), starts on PDF page 18 | One concertgoer's experience, including individual hearing needs | Reception, crowding, simple signage and individual haptic preferences |
| [Interview 5 — Syifa / P5](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf#page=23), starts on PDF page 23 | Concert entry, separation, messaging, attention and sensory preferences | Different queue numbers separated friends; delayed WhatsApp messages, loud music, battery limits and crowding complicated coordination; vibration should be adjustable or disabled |
| [Google Forms survey screenshot](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/images/google-forms-survey-evidence.png) | 27 responses to a question about the greatest difficulty at concerts/music festivals; visible written-response excerpts | 48.1% selected locating or reuniting with friends; 29.6% selected communicating with friends |
| [Usability Testing Transcript](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf) | Three-page post-test discussion with Participants 1–5 | Useful directional guidance; sideways-movement inconsistency, subtle brightness changes and unclear proximity dots |
| [Nayaka early concept evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md) | Phone representation and narrated concept; two apparent respondents, speaker attribution partly inferred | Value of short messages; unclear interpretation of lights; occasional rather than constant use |
| [Amy evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Evaluation_Amy.docx) | Scenario walkthrough and think-aloud interview with two proxy users | Reciprocity, recipients, location consent, accuracy expectations and SOS trade-offs |
| [Nayaka research pack](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/README.md) | Linked netnography and literature | Contextual support and design principles; not a representative survey |

## Google Forms survey evidence

![Original Google Forms screenshot showing 27 responses: 48.1% selected locating or reuniting with friends, and 29.6% selected communicating with friends; visible written responses describe reception, noise and crowding](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/research-findings/team/images/google-forms-survey-evidence.png)

The supplied screenshot shows **27 responses**. **48.1%** selected locating or reuniting with friends as their greatest difficulty, while **29.6%** selected communicating with friends. These findings support the focus on reconnection and quick signals.

The visible written responses describe poor reception, difficulty contacting a separated friend, loud music and crowded venues. Only the two percentages explicitly labelled in the screenshot are reported here. The original screenshot is preserved unchanged in the repository.

## Consolidated findings

### 1. Reliable coordination matters at moments of separation

P1 described returning after buying water and failing to locate the group; delayed messages and inaudible calls prolonged reconnection. P2 described moving to an agreed landmark after unsuccessful messaging. P3 also described agreeing on a spot because friends could not rely on calls when reception failed. P5 described separation caused by different entry queue numbers and delayed WhatsApp messages while coordinating with a friend. Together, these accounts show why a useful system must handle both intentional separation and changing locations.

**Design implication:** prioritise short updates and reconnection. Keep a pre-agreed checkpoint as a social fallback. A direct radio link can reduce dependence on venue internet for the physical pair, but range and crowd reliability must be tested.

### 2. Quick messages reduce interaction effort but need social meaning

P2 wanted essential messages without exposing a phone in the crowd. P1 described relaying information through the nearest friend and sometimes avoiding requesting a break. Amy's evaluation found that a status such as taking a break still leaves recipients unsure whether to follow, wait or continue.

**Design implication:** let users prepare messages before the event and combine status with intention, for example “Taking a break - I'm okay” or “Meet at our checkpoint”. Keep the wearable menu short. Do not assume a delivery acknowledgement is human understanding.

### 3. Group coordination work is uneven

P2 described a relative preparing maps, tickets and schedules and then being asked for information repeatedly. P1 also described reliance on a main organiser. This suggests an opportunity to distribute essential information rather than create another tool that one person must manage for everyone.

**Design implication:** each person should operate their own band and choose what to share. Evaluate the experience from sender and recipient roles, including who decides to move or wait.

### 4. Direction cues create expectations of precision

The early evaluation required an explanation of the lights. Amy's proxy users found the central arrow clearer, but warned that an exact number could imply precise tracking and a safe walking route.

**Design implication:** combine an arrow, named friend and colour cue; disclose approximation and uncertainty. Current physical guidance is north-referenced and requires two phone locations. Avoid wording that instructs a wearer to follow the arrow as a safe route through barriers or crowds.

### 5. Accessibility requires choice

Research supports investigating visual and optional tactile cues without treating attendees' sensory preferences as uniform. Interviewees wanted control over vibration intensity and an off option, and worried about continuous or confusing vibration. P4’s account cautions against assuming that all hard-of-hearing attendees need the same support.

**Design implication:** retain readable text and non-colour information. The simulator has a haptics on/off control and reduced-motion handling; the physical boards currently have no vibration motor. Adjustable physical intensity remains a requirement for any later haptic implementation.

### 6. Autonomy affects trust and adoption

P2 wanted optional use, clear sharing controls and reasonable cost. Amy's evaluation identified pressure to remain trackable and wanted consent and temporary sessions. P1 also wanted control over what was shared with the group.

**Design implication:** design friend-finding as a voluntary, temporary interaction. The current /phone page explicitly starts and stops location updates, but does not implement a per-search acceptance or privacy mode on the watch.

## Literature and critical use of evidence

Turchet, West and Wanderley's [musical haptic wearable research](https://doi.org/10.1007/s00779-020-01395-2), also [summarised by their laboratory](https://www.idmil.org/publication/touching-the-audience-musical-haptic-wearables-for-augmented-and-participatory-live-music-performances/), reports concert experiments in which appreciation of vibration varied. This supports investigating personalisation and adaptation. It does **not** establish that PulseBand's messages, direction or accessibility are effective; the devices and tasks differ.

The research pack links online discussions about [finding friends without reception](https://www.reddit.com/r/aves/comments/11ewu0u/finding_people_at_raves_when_theres_no_cell/) and [phone use during coordination](https://www.reddit.com/r/aves/comments/1pglwa1/unpopular_opinion_i_hate_having_to_spend_so_much/). Treat these as examples of community concerns, with dates and context checked before using them as evidence. They do not establish how common the problems are.

## Limits and next research

- This is a small qualitative sample and includes proxy users. It cannot represent all concerts, cultural contexts or accessibility needs.
- Interview accounts are retrospective; they do not substitute for observation in the intended use environment.
- The early test was narrated and Amy's evaluation was a mock-up walkthrough. Neither establishes unassisted physical task performance.
- The supplied Google Forms screenshot establishes 27 responses and the two labelled percentages above. It shows only some written responses; the full response export, recruitment method and collection date were not supplied. This is contextual survey evidence rather than prototype task-performance data.
- Further research should observe two-person coordination, message interpretation, consent and recovery when direction or communication fails.

Use [[Experience Requirements]] to trace these findings into the design. Add de-identified contextual photos and a genuine affinity-map artefact if available; the theme summary above does not claim a team workshop took place.

*Interview sources consolidated and the supplied survey screenshot added on 19 October 2026. PDF page numbers refer to the combined interview document.*
