[[Home]] · [[Experience Requirements]] · [[Evaluation and Iteration]]

## Research question and evidence

**How might technology help concert and festival attendees stay connected, communicate, and navigate crowded venues without distracting them from the live experience?**

The research examines communication, separation, attention and accessibility in concert-going groups. The synthesis below reports the documents currently in the repository. Participant codes A1 and A2 replace names in this wiki; they do not imply that the original files have already been anonymised.

| Evidence | Method and scope | What it contributes |
| --- | --- | --- |
| [Amy Interview 1](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Amy%20Interview%201.docx), 16 August 2026 | Remote semi-structured interview, A1 | Delayed messages, water-buying separation, landmarks, attention and break communication |
| [Amy Interview 2](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Amy%20Interview%202.docx), 17 August 2026 | Remote semi-structured interview, A2 | Planned separation, unequal coordination work, phone handling and minimal wearable actions |
| [Nayaka interview analysis](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/interview-01-analysis.md) | One concertgoer's qualitative account; [transcript](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/interview-01-transcript.md) | Reception, crowding, simple signage and individual haptic preferences |
| [Nayaka early concept evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md) | Phone representation and narrated concept; two apparent respondents, speaker attribution partly inferred | Value of short messages; unclear interpretation of lights; occasional rather than constant use |
| [Amy evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/Evaluation_Amy.docx) | Scenario walkthrough and think-aloud interview with two proxy users | Reciprocity, recipients, location consent, accuracy expectations and SOS trade-offs |
| [Nayaka research pack](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/README.md) | Linked netnography and literature | Contextual support and design principles; not a representative survey |

## Consolidated findings

### 1. Reliable coordination matters at moments of separation

A1 described returning after buying water and failing to locate the group; delayed messages and inaudible calls prolonged reconnection. A2 described moving to an agreed landmark after unsuccessful messaging. Their accounts show why a useful system must handle both intentional separation and changing locations.

**Design implication:** prioritise short updates and reconnection. Keep a pre-agreed checkpoint as a social fallback. A direct radio link can reduce dependence on venue internet for the physical pair, but range and crowd reliability must be tested.

### 2. Quick messages reduce interaction effort but need social meaning

A2 wanted essential messages without exposing a phone in the crowd. A1 described relaying information through the nearest friend and sometimes avoiding requesting a break. Amy's evaluation found that a status such as taking a break still leaves recipients unsure whether to follow, wait or continue.

**Design implication:** let users prepare messages before the event and combine status with intention, for example “Taking a break - I'm okay” or “Meet at our checkpoint”. Keep the wearable menu short. Do not assume a delivery acknowledgement is human understanding.

### 3. Group coordination work is uneven

A2 described a relative preparing maps, tickets and schedules and then being asked for information repeatedly. A1 also described reliance on a main organiser. This suggests an opportunity to distribute essential information rather than create another tool that one person must manage for everyone.

**Design implication:** each person should operate their own band and choose what to share. Evaluate the experience from sender and recipient roles, including who decides to move or wait.

### 4. Direction cues create expectations of precision

The early evaluation required an explanation of the lights. Amy's proxy users found the central arrow clearer, but warned that an exact number could imply precise tracking and a safe walking route.

**Design implication:** combine an arrow, named friend and colour cue; disclose approximation and uncertainty. Current physical guidance is north-referenced and requires two phone locations. Avoid wording that instructs a wearer to follow the arrow as a safe route through barriers or crowds.

### 5. Accessibility requires choice

Research supports investigating visual and optional tactile cues without treating attendees' sensory preferences as uniform. Interviewees wanted control over vibration intensity and an off option, and worried about continuous or confusing vibration.

**Design implication:** retain readable text and non-colour information. The simulator has a haptics on/off control and reduced-motion handling; the physical boards currently have no vibration motor. Adjustable physical intensity remains a requirement for any later haptic implementation.

### 6. Autonomy affects trust and adoption

A2 wanted optional use, clear sharing controls and reasonable cost. Amy's evaluation identified pressure to remain trackable and wanted consent and temporary sessions. A1 also wanted control over what was shared with the group.

**Design implication:** design friend-finding as a voluntary, temporary interaction. The current /phone page explicitly starts and stops location updates, but does not implement a per-search acceptance or privacy mode on the watch.

## Literature and critical use of evidence

Turchet, West and Wanderley's [musical haptic wearable research](https://doi.org/10.1007/s00779-020-01395-2), also [summarised by their laboratory](https://www.idmil.org/publication/touching-the-audience-musical-haptic-wearables-for-augmented-and-participatory-live-music-performances/), reports concert experiments in which appreciation of vibration varied. This supports investigating personalisation and adaptation. It does **not** establish that PulseBand's messages, direction or accessibility are effective; the devices and tasks differ.

The research pack links online discussions about [finding friends without reception](https://www.reddit.com/r/aves/comments/11ewu0u/finding_people_at_raves_when_theres_no_cell/) and [phone use during coordination](https://www.reddit.com/r/aves/comments/1pglwa1/unpopular_opinion_i_hate_having_to_spend_so_much/). Treat these as examples of community concerns, with dates and context checked before using them as evidence. They do not establish how common the problems are.

## Limits and next research

- This is a small qualitative sample and includes proxy users. It cannot represent all concerts, cultural contexts or accessibility needs.
- Interview accounts are retrospective; they do not substitute for observation in the intended use environment.
- The early test was narrated and Amy's evaluation was a mock-up walkthrough. Neither establishes unassisted physical task performance.
- Survey findings are mentioned in the early transcript, but a survey dataset and analysis were not established in the reviewed evidence. No percentages or sample sizes are claimed here.
- Further research should observe two-person coordination, message interpretation, consent and recovery when direction or communication fails.

Use [[Experience Requirements]] to trace these findings into the design. Add de-identified contextual photos and a genuine affinity-map artefact if available; the theme summary above does not claim a team workshop took place.
