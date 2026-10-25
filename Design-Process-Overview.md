[[Home]]

## Our starting point

We started PulseBand with a familiar problem: losing track of friends at a concert or festival. Someone goes to buy water, take a break or watch another performer, and finding each other again becomes difficult. Calls are hard to hear and messages can arrive after someone has already moved. We wanted a wearable that could make these small moments easier without keeping people on their phones.

Our research question is: **How might technology help concert and festival attendees stay connected, communicate, and navigate crowded venues without distracting them from the live experience?** We focused on prepared messages, clear sender information and simple direction cues. The result is a working prototype alongside a web simulation used to explore the interface.

## Research shaped the priorities

Our survey received 27 responses. Thirteen people (48.1%) selected locating or reuniting with friends as their greatest difficulty, and eight (29.6%) selected communicating with friends. These were the two biggest problems, so we made them the focus of PulseBand.

Written answers described poor reception, music that made calls hard to hear and difficulty typing while surrounded by people. Some had to leave the performance area to find a signal. This led us towards a wearable that could show a simple direction and send prepared messages without typing. Ten respondents wanted a friend's approximate direction or distance, and five wanted quick updates, which also supported these choices.


Interviews 1 and 2 describe delayed group messages, loud environments and reconnection using landmarks. Participant 1 described being unable to find friends after buying water, while Participant 2 described the extra coordination work carried by a relative. Both wanted short essential communication, control over sharing and fewer interruptions. In Interview 3, Serafina's participant described agreed meeting spots when phone reception failed. This helped us see that friends should be able to do different things during an event and still have a way to reconnect.

Interview 4, conducted by Nayaka, similarly identifies unreliable reception and crowding as central issues. It also cautions against treating hearing needs as uniform: vibration can be useful, uncomfortable or distracting depending on the person. Interview 5, conducted by Syifa, describes separation during entry, delayed WhatsApp messages, loud music and a preference for controllable vibration. The interviews led us to prioritise brief group signals and reconnection over a large entertainment feature set. The research also contains memory-bookmarking and music-haptic ideas; those remain outside the implemented core.

The survey helped us choose the main problems, while the interviews helped us understand them in more detail.

## From concept to wearable interaction

Our early concept showed the wristband interface on a phone, with different colours for friends and prepared messages. The early evaluations by Nayaka, Amy, Serafina and Syifa used web screens or mock-ups, before the physical bands were ready. Feedback from the early evaluations helped us understand what was clear and what was confusing. People liked the idea of quick interactions and could follow the Back, OK and Next controls, but the meaning of the lights needed explanation. An exact distance could also make the direction seem more accurate than it really was. These findings helped us think about clearer cues and how to explain the limits of friend-finding. In Serafina's concept testing, two participants liked prepared messages, customisation and the simple watch design. One suggested clear instructions or a short video showing how to use it. In Syifa's walkthrough, one participant needed clearer button and colour explanations, wanted permission before being found, and suggested more specific messages and replies. They also raised concerns about accidental SOS use.

Our current web interface retains simple navigation, friend names and colour labels. Finding a friend displays a central direction cue alongside lights; simulation controls allow the team to change proximity, direction and availability explicitly. Quick signals include status and intention, such as taking a break or meeting up. Confirmation and result screens make actions visible. A separate red SOS control requires three OK confirmations, with cancellation available.

![Earlier PulseBand concept](https://github.com/terserahdehh/DesignProposal---DECO3500/raw/refs/heads/main/prototype/static/Initial%20Idea.png)

*Figure 1. Earlier concept asset retained in the repository. The current wearable interface is constructed in code; this asset documents an earlier design stage.*

## Building the prototype

We first built the interface as a web prototype so we could try the screens, controls and group scenarios before buying hardware. This version let us simulate messages, friend direction and distance. It was useful for discussing the interaction, but it could not show whether the real friend-finding system would work.

At our Week 9 presentation, the tutor raised this concern because Find Friend was one of our main features. We explained our plan to buy ESP32 round touch LCD boards and then focused on building the physical prototype. Nayaka mainly handled hardware and coding, with Serafina and Syifa helping. Amy focused on the video at this stage.

By Week 12, we had two physical ESP32 bands, configured as Nayaka and Syifa. They can send messages directly to each other using ESP-NOW. Bluetooth connects the companion page to a band for setup. Users can prepare messages on the companion page, save them to the band and then select them on the watch. Incoming messages appear as popups showing who sent them. This keeps typing off the small wrist display.

## Location and implementation learning

The hardware has no GPS or magnetometer. Each wearer therefore needs to share their own phone's location with their band. The bands use those coordinates to estimate distance and direction from north. The arrow and coloured light help show this, with the light becoming brighter as the distance decreases. The display does not adjust when the wearer turns their wrist. Using one laptop's location for both bands also cannot track two people moving separately.

The arrow disappears when the location is too old or uncertain to give useful guidance. During development, we also worked on repeated message popups, connection problems and touch controls. If the location is unreliable, showing no direction is more useful than leaving a misleading arrow on screen.

## Physical prototype testing

Five participants tried Find Friend using two physical ESP32 bands and gave feedback on the arrow, proximity lights and dots on the display. They found the direction cue useful but noticed that it could be inconsistent when moving sideways. Changes in brightness were hard to see, and the four proximity dots were not clear. This showed us where the interface still needed work: direction should be more consistent, proximity changes more noticeable and the display less crowded.

## Evaluation and critical reflection

Our evaluation combined early concept feedback, scenario walkthroughs and later friend-finding tests. Early feedback exposed confusion about the lights and the meaning of short messages: “Taking a break” can leave friends unsure whether to wait, follow or continue. Later participants found directional guidance useful but reported inconsistent cues during sideways movement, subtle brightness changes and unclear proximity dots. We learnt that the display needs to be easy to read and that both friends need to understand what a message asks them to do. The current prototype can confirm that a message reached the other band, but not that the person read it. Reply options such as “I'll wait” or “Not now” could help friends agree on a plan, but are not implemented.

Communication, coordination and cooperation helped us think about what happens after a message arrives. PulseBand can send information and show where a friend might be, but the two people still need to agree who waits and who moves. An arrow also cannot account for a barrier or a crowded path. A shared meeting point remains useful even with the wearable.

The software and hardware checks helped us test messages, controls and failure states. We have not established how well the full system works at a concert, including radio range in crowds, location accuracy, comfort and screen visibility. We also need to understand whether two people can use the messages and direction cues without our explanation.

## Team contributions

All four members contributed interview analysis, online research and secondary research. Amy conducted Interviews 1 and 2 and the scenario evaluation, created the brochure and video. Serafina conducted Interview 3 and early concept user testing, created the promotional website and poster with Syifa, and edited the video created by Amy. Nayaka conducted Interview 4, contributed research synthesis and early feedback, and mainly handled hardware, coding, technical integration and deployment. Syifa conducted Interview 5 and an early concept walkthrough. Serafina and Syifa also helped with hardware and coding. We coordinated through WhatsApp and discussions in class.

Our website, poster, brochure and videos introduce the concept and show the prototype. The demonstration is designed for two visitors to send and receive messages, with an explanation of how location sharing works and its limits.

## Evidence and references

- [Combined Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf): all five interviews, 26 pages; Amy (Interviews 1 and 2), Serafina (Interview 3), Nayaka (Interview 4), Syifa (Interview 5).
- [Amy's evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/evaluation.md) and [Nayaka's early evaluation](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md).
- Turchet, L., West, T. J., & Wanderley, M. M. *Touching the audience: musical haptic wearables for augmented and participatory live music performances*. DOI: [10.1007/s00779-020-01395-2](https://doi.org/10.1007/s00779-020-01395-2). This research helped us consider optional vibration and individual preferences; our prototype does not include a physical vibration motor.
