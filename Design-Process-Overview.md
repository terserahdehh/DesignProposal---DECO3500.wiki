[[Home]]

## Our starting point

We started PulseBand with a familiar problem: losing track of friends at a concert or festival. Someone leaves to buy water, take a break or watch another performer, and finding each other becomes difficult. Calls are hard to hear and messages can arrive after someone has moved. We wanted a wearable that could help without keeping people on their phones.

Our research question was: **How might technology help concert and festival attendees stay connected, communicate, and navigate crowded venues without distracting them from the live experience?** We focused on prepared messages and simple friend-finding cues.

## What the research told us

Our survey received 27 responses. Thirteen people (48.1%) chose locating or reuniting with friends as their greatest difficulty, and eight (29.6%) chose communicating with friends. These were the two biggest problems, so they became our focus. Ten respondents wanted a friend's approximate direction or distance, and five wanted quick updates.

Written answers described poor reception, loud music and difficulty typing in crowds. Some people left the performance area to find a signal. Others avoided separating because they worried they would not find their friends again. This supported a wearable with quick messages and direction cues.

The five interviews added detail. Amy's two participants described delayed messages, finding landmarks and the work of organising a group. Serafina's participant used agreed meeting spots when reception failed. Nayaka's participant highlighted crowding, communication difficulties and individual preferences for vibration. Syifa's participant described separation during entry, delayed WhatsApp messages and difficulty hearing friends.

Together, these findings suggested that people needed an easier way to reconnect while still being free to do different things during an event. Vibration and memory-bookmarking were also explored, but did not become part of the physical prototype.

## Exploring the interface

Our early web prototype showed a watch interface with friend colours, prepared messages and Find Friend. Messaging, direction and distance were simulated. Nayaka, Amy, Serafina and Syifa each gathered feedback on this early version.

Participants liked quick messages, customisation and a familiar watch shape. However, some needed explanations of the buttons and lights. Serafina's testing highlighted a need for instructions or a short how-to video. Amy and Syifa's walkthroughs raised questions about recipients, replies, location permission and SOS. Participants also warned that an exact distance could make the arrow look more accurate than it was.

This feedback supported keeping the menu short and using names, text and colour together. It also showed that messages needed enough context. “Taking a break” could mean wanting time alone or asking a friend to join.

The wristband suited the brief interactions we wanted: checking a cue or selecting a message without holding another object. In Serafina's testing, a participant preferred it to a necklace because they expected it to be less intrusive. We kept typing and message setup on the companion page, where there was more space. Visual messages also avoided depending on a call that could be drowned out by music. This was the reasoning behind the form and interaction, rather than proof that the device would be comfortable for everyone.

![Earlier PulseBand concept](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/prototype/static/Initial%20Idea.png)

*Figure 1. An earlier concept showing the wearable idea before the physical prototype.*

## Moving to physical bands

At our Week 9 presentation, the tutor was concerned that Find Friend was still simulated despite being a main feature. We explained our plan to buy ESP32 round touch LCD boards and then focused on the hardware. Nayaka mainly handled coding and hardware, with Serafina and Syifa helping. Amy focused on the video at this stage.

By Week 12, we had two physical ESP32 bands. They exchange messages directly using ESP-NOW, while Bluetooth connects the companion page to a band for setup. Users prepare messages on the companion page, save them to the band and select them on the watch. Incoming popups show who sent the message. SOS requires three OK presses and alerts the paired friend, not event staff.

The bands have no built-in GPS or compass. Each wearer shares their own phone's location, which the bands use to estimate distance and direction from north. The arrow does not turn with the wrist. Its accuracy depends on the coordinates, and it disappears when the location is too old or uncertain. These limits shaped what we could demonstrate.

## Testing the physical prototype

Five participants tried Find Friend using two physical ESP32 bands. They found the arrow useful, but noticed inconsistent direction when moving sideways. Brightness changes were hard to see, and the four proximity dots were confusing or went unnoticed.

The feedback pointed towards clearer direction, stronger proximity feedback and fewer indicators. One suggestion was faster blinking as friends got closer. These were suggested improvements, rather than confirmation that every change had been implemented.

## What we learnt

The testing showed that a simple display still needs clear meaning. Participants needed to understand the lights, the controls and what a message asked them to do. Confirming that a message reached another band does not tell us whether the person read it or agreed on a plan.

Communication, coordination and cooperation helped us think about this difference. Sending information supports communication. Agreeing who waits or moves supports coordination. Finding each other requires both people to act on that plan. Dedicated replies and permission for each finding request are not implemented in the current prototype.

The arrow also cannot account for barriers or a crowded path, so an agreed meeting point remains useful. Our testing has not established how reliably the system works at a concert, including location accuracy, radio range, comfort and visibility.

## Team contributions

All four members contributed interview analysis, online research and secondary research. Amy conducted Interviews 1 and 2 and a scenario evaluation, created the brochure and video, revised content and edited poster. Serafina conducted Interview 3 and early user testing, created the website and poster with Syifa, and edited Amy's video. Syifa conducted Interview 5 and an early walkthrough, and helped with hardware and coding. Nayaka conducted Interview 4 and early concept testing, and mainly handled coding, hardware integration and deployment. Serafina also helped with hardware and coding. We coordinated through WhatsApp and discussions in class.

## Evidence and references

- [Combined Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf): all five interviews, 26 pages; Amy (Interviews 1 and 2), Serafina (Interview 3), Nayaka (Interview 4), Syifa (Interview 5).
- Early user testing: [Nayaka](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md), [Amy](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/evaluation.md), [Serafina](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/serafina/usability-test-01.md) and [Syifa](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/syifa/usability-test-01.md).
- Turchet, L., West, T. J., & Wanderley, M. M. *Touching the audience: musical haptic wearables for augmented and participatory live music performances*. DOI: [10.1007/s00779-020-01395-2](https://doi.org/10.1007/s00779-020-01395-2). This research helped us consider optional vibration and individual preferences; our prototype does not include a physical vibration motor.
