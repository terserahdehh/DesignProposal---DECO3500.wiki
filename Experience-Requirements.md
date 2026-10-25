[[Home]]

## What we wanted to support

PulseBand focuses on helping friends find each other and send quick updates at concerts. We wanted people to use it briefly, then return their attention to the event.

## What the research showed

In our survey of 27 people, 13 chose finding or reuniting with friends as their biggest difficulty, and 8 chose communicating with friends. When asked what would help, 10 chose a friend's approximate direction or distance, and 5 chose quick updates.

The written responses and interviews explained why these tasks were difficult: poor reception, loud music and typing in a crowd. Some people had to leave the performance area to find a signal. Others stayed together because they worried they would not find each other again.

The early web tests helped us understand the screens and controls. The later test with two physical bands showed that the arrow could be inconsistent, brightness changes were hard to notice and the four dots were confusing.

## Requirements and current prototype

| What we found | What users need | Current prototype |
| --- | --- | --- |
| Finding friends was the biggest survey problem. Ten respondents wanted approximate direction or distance. | A simple cue showing where a friend is and whether they are getting closer. | An arrow, approximate distance and coloured light based on shared phone locations. Accuracy depends on those locations. |
| Survey respondents and interviewees described poor mobile reception. | A way to exchange messages without relying on venue mobile reception. | The two bands send messages directly using ESP-NOW when within radio range. Bluetooth connects the companion page to a band for setup. |
| Loud music made talking difficult, and typing was inconvenient. Early testers liked prepared messages. | Short messages that can be sent without typing on the watch. | Users select a prepared message and confirm before sending. |
| Some participants liked choosing their own messages and wanted the wording to be clearer. | Messages that suit the group and explain what the sender wants. | Users can edit messages on the companion page and save them to the band. Dedicated reply buttons are not included. |
| Participants wanted to know who would receive a message and whether it arrived. | Clear sender, recipient and delivery information. | The band names the recipient before sending and the sender on incoming messages. Delivery confirmation means the other band received it, not that the person read it. |
| Early testers needed explanations of controls and friend colours. Physical testers found brightness changes and dots unclear. | Simple controls and visual cues that are easy to understand. | The prototype has Back, Next and OK controls, text labels, an arrow and coloured light. Stronger proximity feedback and fewer unclear indicators were suggested improvements. |
| Some participants wanted a choice about being found. | Control over when location is shared. | Users can start and stop sharing through the companion page. The watch does not ask permission for each Find Friend request. |
| Early testers could interpret the arrow as a route or expect an exact location. | A clear explanation of what direction and distance mean. | Direction is approximate and measured from north. The arrow does not turn with the wrist, show a walking route or stay visible when location is too old or uncertain. |
| Participants understood SOS but raised concerns about mistakes and ease of use. | A deliberate alert with a clear destination and a way to cancel. | Three OK presses send SOS to the paired friend. Users can cancel before sending. It does not contact staff or emergency services. |

## Example situations

**Sending an update.** One friend leaves to get water and sends a prepared message. The other friend can see who sent it and decide whether to wait or continue.

**Finding each other.** Each wearer shares their own phone's location. The band gives an approximate direction, while the wearer chooses a safe path around people and barriers.

**When location is unavailable.** If the location is too old or uncertain, the band hides the arrow. Friends can use a meeting point they agreed on beforehand.

**Changing a decision.** A user can cancel a message before sending, cancel SOS before confirmation or stop sharing location on the companion page.

## Thinking about the group interaction

Communication means getting a message to a friend. Coordination means agreeing what to do next, such as choosing a meeting point or deciding who waits. Cooperation means both people acting on that plan.

Our tests showed why all three matter. A message can arrive without making the next step clear. Friends also move, messages can be delayed and a direct arrow cannot account for barriers in the venue.

## Current limits

The physical prototype connects two bands. Larger groups are only simulated in the web version. The bands have no built-in GPS, compass or vibration motor, and they do not provide indoor positioning or walking routes.

## Framework and validation traceability

[The repository's framework application](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/docs/PROTOTYPE-SCOPE.md) explicitly connects communication, coordination, collaboration, time/place and location to the prototype. It cites Ellis, Gibbs and Rein (1991), and distinguishes device acknowledgement from social agreement. This is the current analytical account; its publication date does not establish when historical requirements were first written.

Current acceptance questions are whether an unfamiliar wearer can select the intended recipient, cancel an unwanted action, recognise stale/uncertain guidance, interpret north up and identify SOS as a paired-friend alert. Automated browser tests cover state and protocol handling. They do not establish unassisted use or successful coordination by people; those remain human evaluation questions.

## Social-wearables framework

[[Design Frameworks]] maps Dagan et al.'s input, intentionality and output-perception questions to the current design. Deliberate message confirmation, opt-in ongoing location updates, visible sender/recipient labels, potential bystander visibility and the missing per-request refusal are considered together. [[Design Process Overview]] includes the credited framework image and relevant research citations.
