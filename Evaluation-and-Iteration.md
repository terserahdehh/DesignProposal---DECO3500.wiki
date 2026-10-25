[[Home]]

## Early web prototype testing

These sessions used the early web interface or screen mock-ups, before the physical bands were ready. We explained the idea and asked people what they understood and expected. Messaging, friend-finding and SOS were still simulated.

### Nayaka's testing

Nayaka presented the early wearable interface on a phone. Participants liked the idea of sending short messages without taking out a phone, especially when music made talking difficult. They preferred keeping the interaction simple.

The lights needed more explanation: it was not immediately clear whether they showed a friend's direction or how close they were. Participants also thought the device would be most useful when separated from friends, rather than throughout the whole event. The session explored the concept, not working Bluetooth or location tracking.

### Amy's testing

Amy walked two participants through the early screens and festival scenarios. They liked prepared messages, but wanted clearer information about who would receive them and whether they had arrived. A message such as “Taking a break” left them unsure whether to wait, join the person or continue watching.

They also wanted to know when someone was trying to find them and have a choice about sharing. The arrow was easier to understand than the light, but the distance could look too exact or suggest a safe walking route. SOS feedback raised questions about accidental presses and whether three confirmations would be easy during an emergency. These were reactions to the web interface and proposed behaviour, not tests of physical bands.

### Serafina's testing

Serafina showed the early concept to two participants. They liked the prepared messages because typing on a watch would be tedious, and liked being able to customise the messages. The simple menu, few buttons and familiar watch shape also appealed to them.

One participant suggested clear instructions or a short video showing how to use the band. They preferred a wristband to a necklace, which they expected to be less comfortable. This feedback supported keeping the interaction simple and explaining the controls before use.

At this stage, friend-finding was still simulated. The discussion gave us feedback on the idea and design, rather than evidence of working location tracking.

### Syifa's testing

Syifa walked one participant through the early screens. They liked prepared messages and a simple menu, but needed an explanation of Back, Next and the friend colours. They wanted to know who was disconnected and who would receive a message.

They also found “Taking a Break” unclear and suggested messages such as “Come join me” and “Coming”. For Find Friend, they expected the other person to be notified and able to refuse. They found the arrow clearer than the light, but initially assumed they could walk straight towards the friend. This showed why the display needs to explain that direction is not a walking route.

The participant understood that SOS went to friends, but worried about accidental use or jokes. They suggested a cancellation period and clear information about who needed help. The session used the interface concept, not working tracking hardware.

## Physical prototype testing

In the later Find Friend testing, five participants tried **two physical ESP32 bands**. They tested the direction arrow, proximity lights and the four dots on the display. This was separate from the earlier web prototype sessions.

Participants found the direction cue useful, but said it could become confusing when moving sideways. Changes in light brightness were also difficult to notice. The four proximity dots did not add much useful information and made the display harder to understand.

| Feedback | What we learnt |
| --- | --- |
| The direction cue was useful but could be inconsistent. | The direction needs to be easier to follow when someone moves. |
| Changes in brightness were too subtle. | Getting closer needs to produce a more noticeable change. One suggestion was faster blinking. |
| The four dots were unclear. | Extra indicators can make the screen more confusing rather than more helpful. |

These findings point towards clearer direction, stronger proximity feedback and a simpler display. They describe what needs improvement, rather than changes we have confirmed in every version of the prototype.

## What this means for the design

**Keep the interaction short.** People liked being able to send a prepared message instead of typing. The companion page lets them prepare messages before using the band.

**Make messages clear.** A message needs enough context for the friend receiving it. “Meet at our checkpoint” gives a clearer next step than a status alone. The band shows the recipient before sending and the sender when a message arrives.

**Help both friends make a plan.** Finding someone still involves deciding who moves and who waits. The current bands can exchange messages, but they do not have dedicated “I'll wait” or “Not now” reply buttons.

**Be clear about location accuracy.** A distance on screen can look exact even when the coordinates are inaccurate. Our bands show an approximate direction from north; they do not give a route through the crowd or adjust to the direction the wearer's wrist is facing.

**Give people control.** Users can start and stop sharing location on the companion page. Accepting or refusing each Find Friend request on the watch is not implemented.

**Keep SOS understandable.** The current version needs three OK presses to send an alert to the paired friend. It does not contact event staff. Earlier feedback raised concerns about whether three presses would be easy enough in a stressful situation.

## Other checks on the physical bands

Alongside user feedback, we tested messages between the two bands, saved messages, incoming popups, touchscreen controls and SOS confirmation. Development also involved fixing repeated popups, connection problems and unwanted touch actions.

These checks helped us get the prototype working. They do not tell us how reliably it would work in a busy concert. Location accuracy, radio range in crowds, comfort and visibility still need testing in that setting.

## Supporting material

- [Syifa's concept testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/syifa/usability-test-01.md)
- [Serafina's concept testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/serafina/usability-test-01.md)
- [Nayaka's early web prototype testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/andhika-nayaka/usability-test-01.md)
- [Amy's early web prototype testing](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/amy/evaluation.md)
- [Physical Find Friend testing transcript](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-transcript.pdf)
- [Testing video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4)
