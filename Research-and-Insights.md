[[Home]]

## What we wanted to understand

**How might technology help concert and festival attendees stay connected, communicate, and navigate crowded venues without distracting them from the live experience?**

We looked at how people communicate, get separated and use their phones at concerts, as well as their different accessibility needs. **[Read all interview transcripts in one PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf)**: five interviews across 26 pages. All five interviews are collected in this PDF.

Participant labels P1–P5 below refer to Participants 1–5 in the combined PDF. Evaluation participant labels belong to separate sessions.

| Evidence | Scope | What it contributes |
| --- | --- | --- |
| Interview 1 — Amy / P1 (page 1) | Concert attendance, communication and group coordination | Delayed messages, water-buying separation, landmarks, attention and break communication |
| Interview 2 — Amy / P2 (page 6) | Festival experiences, intentional separation and wearable preferences | Planned separation, unequal coordination work, phone handling and minimal wearable actions |
| Interview 3 — Serafina / P3 (page 11) | Concert/festival experiences, reception, staying together and venue information | Agreed meeting spots, difficult communication without signal, and brief access to useful event information |
| Interview 4 — Nayaka / P4 (page 18) | One concertgoer's experience, including individual hearing needs | Reception, crowding, simple signage and individual haptic preferences |
| Interview 5 — Syifa / P5 (page 23) | Concert entry, separation, messaging, attention and sensory preferences | Different queue numbers separated friends; delayed WhatsApp messages, loud music, battery limits and crowding complicated coordination; vibration should be adjustable or disabled |
| [Nayaka user testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md) | Early web interface shown on a phone; friend-finding and messaging were simulated | Quick messages were useful; friend lights needed explanation; most useful when friends were separated |
| [Amy user testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/evaluation.md) | Early web screens and scenarios reviewed by two participants; no physical bands | Clearer recipients and messages, replies between friends, permission before finding someone, and clear SOS use |
| [Serafina user testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/serafina/usability-test-01.md) | Two participants reviewed the early web concept; no physical bands. | Prepared messages and customisation were useful; the simple watch design appealed; clear instructions or a short how-to video were suggested. |
| [Syifa user testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/syifa/usability-test-01.md) | One participant reviewed the early web screens; no physical bands. | Clearer buttons and friend colours, permission before finding someone, more specific messages and replies, and clearer SOS use. |
| [Physical prototype testing (5 participants)](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf) | Five participants tried two physical ESP32 bands; three-page feedback transcript | Useful directional guidance; sideways-movement inconsistency, subtle brightness changes and unclear proximity dots |

## Research by each team member

Alongside the interviews, each of us looked at online discussions and related research, then analysed the interview findings.

| Team member | Research and main findings |
| --- | --- |
| Serafina | Interview 3, Reddit discussions about concert experiences and research on festival mobile apps. Her analysis highlighted poor reception, agreed meeting points, feeling safer with friends and a preference for a small wearable with simple signals. She also tested the early concept with two participants. |
| Syifa | Interview 5, Reddit discussions about losing friends and time spent finding them, and research on festival mobile apps. Her analysis highlighted delayed messages, loud music, crowded spaces, low battery and the stress of being separated. She also carried out an early concept walkthrough with one participant. |
| Amy | Interviews 1 and 2, TikTok posts and comments about losing friends and attending concerts together, and research on festival mobile apps. Her analysis highlighted delayed communication, changing locations, group planning, phone use and control over sharing. |
| Nayaka | Interview 4, Reddit discussions about finding friends without reception and phone use at festivals, and research on musical haptic wearables. His analysis highlighted unreliable reception, simple direction cues and giving users control over vibration. |

Across these notes, we found similar problems: friends lose contact, calls are hard to hear and searching takes attention away from the event. This supported our focus on simple friend-finding cues and prepared messages.

[Team research notes](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/research-notes.md)

## What the survey told us

Our survey received **27 responses**. We asked each person which area had caused them the greatest difficulty at a concert or music festival.

| Greatest difficulty | Responses | Percentage |
| --- | --- | --- |
| Locating or reuniting with friends | 13 | 48.1% |
| Communicating with friends | 8 | 29.6% |
| Finding stages, facilities or other places in the venue | 3 | 11.1% |
| Using a phone while staying engaged in the event | 3 | 11.1% |

Finding friends and communicating were the two biggest problems, together accounting for 21 of the 27 responses. This is why we made Find Friend and quick messages the focus of PulseBand.

The written answers helped explain what was going wrong. People described weak or missing reception, calls they could not hear over the music, and difficulty typing in a crowd. Some moved away from the performance to find a signal. Others stayed together even when they wanted to do different things, or agreed on a meeting point because messaging was unreliable.

We chose a wristband so people could check a direction or send a short message without repeatedly taking out their phone. The arrow and proximity light were intended to give a simple idea of where a friend was and whether they were getting closer. Prepared messages let users send updates such as “Wait there” or “Meet me” without typing or trying to speak over the music.

The support question also backed these choices: 10 respondents selected a friend's approximate direction or distance, and 5 selected quick updates. These were design preferences, not tests of our prototype.

We wanted the bands to communicate without relying on venue mobile reception. Our physical bands send messages directly using ESP-NOW, while Bluetooth is used for setup. The arrow uses shared phone coordinates, so its accuracy depends on those coordinates.

## What we found

### 1. Finding each other is harder after getting separated

P1 described returning after buying water and failing to locate the group; delayed messages and inaudible calls prolonged reconnection. P2 described moving to an agreed landmark after unsuccessful messaging. P3 also described agreeing on a spot because friends could not rely on calls when reception failed. P5 described separation caused by different entry queue numbers and delayed WhatsApp messages while coordinating with a friend. Together, these accounts show why a useful system must handle both intentional separation and changing locations.

**What this means for PulseBand:** we focused on short updates and finding friends again. The physical bands use a direct radio link, although its reliability in a crowd remains unverified. Agreeing on a meeting point is still a useful backup.

### 2. Short messages help, but need enough context

P2 wanted essential messages without exposing a phone in the crowd. P1 described relaying information through the nearest friend and sometimes avoiding requesting a break. Amy's evaluation found that a status such as taking a break still leaves recipients unsure whether to follow, wait or continue.

**What this means for PulseBand:** users can prepare messages before the event and keep the wrist menu short. Messages such as “Taking a break - I'm okay” or “Meet at our checkpoint” give a friend more context. A delivery confirmation alone does not tell us whether the friend understood.

### 3. One person often ends up organising the group

P2 described a relative preparing maps, tickets and schedules and then being asked for information repeatedly. P1 also described reliance on a main organiser. This suggests an opportunity to distribute essential information rather than create another tool that one person must manage for everyone.

**What this means for PulseBand:** each person needs control over their own band and what they share. Sending a message is only part of the task; both friends still need to decide who moves or waits.

### 4. An arrow can look more accurate than it is

The early evaluation required an explanation of the lights. Participants in Amy's walkthrough found the central arrow clearer, but warned that an exact number could imply precise tracking and a safe walking route.

**What this means for PulseBand:** the interface combines a friend name, colour and arrow. Physical direction uses two phone locations and points relative to north. It gives an approximate bearing, not a safe route through a crowd.

### 5. People need control over sensory feedback

Research supports investigating visual and optional tactile cues without treating attendees' sensory preferences as uniform. Interviewees wanted control over vibration intensity and an off option, and worried about continuous or confusing vibration. P4’s account cautions against assuming that all hard-of-hearing attendees need the same support.

**What this means for PulseBand:** text and labels are important alongside colour. The simulator has a haptics on/off control and reduced-motion handling; the physical boards currently have no vibration motor. Adjustable physical intensity remains a requirement for any later haptic implementation.

### 6. Location sharing needs to be a choice

P2 wanted optional use, clear sharing controls and reasonable cost. Amy's evaluation identified pressure to remain trackable and wanted consent and temporary sessions. P1 also wanted control over what was shared with the group.

**What this means for PulseBand:** people need to choose when to share their location and when to stop. The current /phone page explicitly starts and stops location updates, but does not implement a per-search acceptance or privacy mode on the watch.

## Other research

Serafina, Syifa and Amy also looked at [The Role of Mobile Applications in the Consumer Experience at Music Festivals](https://doi.org/10.3727/152599515X14229071392909). Their notes connected phone use at festivals with communication, event information and battery concerns. This helped us think about small wearable interactions that could reduce repeated phone use.

Turchet, West and Wanderley's [musical haptic wearable research](https://doi.org/10.1007/s00779-020-01395-2), also [summarised by their laboratory](https://www.idmil.org/publication/touching-the-audience-musical-haptic-wearables-for-augmented-and-participatory-live-music-performances/), reports concert experiments in which appreciation of vibration varied. This supports investigating personalisation and adaptation. It does **not** establish that PulseBand's messages, direction or accessibility are effective; the devices and tasks differ.

The research pack links online discussions about [finding friends without reception](https://www.reddit.com/r/aves/comments/11ewu0u/finding_people_at_raves_when_theres_no_cell/) and [phone use during coordination](https://www.reddit.com/r/aves/comments/1pglwa1/unpopular_opinion_i_hate_having_to_spend_so_much/). These discussions illustrate community concerns; they do not establish how common the problems are.

## Research limitations

- We spoke to a small number of people, including people reviewing example scenarios. Their experiences do not represent every concert or accessibility need.
- Interview accounts are retrospective; they do not substitute for observation in the intended use environment.
- The early test was narrated and Amy's evaluation was a mock-up walkthrough. These sessions explored how people understood the screens, rather than how they used the physical bands on their own.
- The survey describes people's past experiences and preferred support. It does not measure how well PulseBand works.
- Further research should observe two-person coordination, message interpretation, consent and recovery when direction or communication fails.


*Interview page numbers refer to the combined five-interview PDF.*

[Survey response totals](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/survey-results.csv)

## Additional literature and framework synthesis

[The literature synthesis](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/literature-and-frameworks.md) connects Lindström and Pettersson (2010) on festival re-planning/shareability, Larsen et al. (2013) on Bluetooth-observed festival mobility and Dagan et al. (2019) on social wearables. [[Design Frameworks]] shows the supplied framework image and maps its questions to current prototype behaviour. These sources contextualise and critique the design rather than stand in for PulseBand user results.
