[[Home]]

## Opportunity

We wanted friends to send quick updates and find each other at concerts without relying on calls or repeatedly checking a phone. The interaction also needs to respect their choice to share location and keep their attention on the event and their surroundings.

## From research to requirements

The survey's two biggest problems were finding friends (13 of 27 responses) and communicating with friends (8 of 27). Poor reception, loud music and difficulty typing helped us decide what the wearable needed to do: give simple direction cues and let people send prepared messages quickly.


All interview references use the [combined Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf), containing Interviews 1–5.

| What users need | What the prototype offers |
| --- | --- |
| Send a quick update without typing on the wrist. | Prepared messages selected on the band. |
| Prepare their own messages before the event. | A companion page for editing and saving messages to the band. |
| Know who they are messaging. | A recipient name before sending and a sender name on incoming messages. |
| Know whether a message arrived. | Confirmation from the receiving band, or a warning if delivery is unconfirmed. This does not mean the person has read it. |
| Get a simple idea of where a friend is. | An approximate arrow and distance based on shared phone locations. |
| Notice when direction is unavailable. | The arrow disappears when locations are too old, uncertain or unavailable. |
| Choose when to share location. | Start and stop controls on the companion page. The watch cannot accept or refuse individual finding requests. |
| Cancel an action or return to another screen. | Back, Next and OK controls, with cancellation before sending. |
| Understand the display without relying only on colour. | Names and text alongside colour cues. The physical bands have no vibration motor. |
| Communicate with another person. | Two physical bands can exchange messages. Larger groups are only represented in the simulator. |
| Send an urgent alert deliberately. | Three OK presses to send SOS to the paired friend, with an option to cancel. It does not contact staff. |

## Core scenarios

1. **Brief separation:** one friend goes for water. They send a prepared status-and-intention message; the other friend identifies the sender and decides whether to wait or continue.
2. **Reconnection:** both wearers supply independent fresh phone locations. One opens Find Direction, checks the north-up bearing while stationary and interprets it alongside venue barriers and an agreed checkpoint.
3. **Unavailable information:** a phone fix expires or a peer disconnects. The wearer recognises uncertainty and uses the agreed meeting plan.
4. **Control and cancellation:** a wearer cancels a message, stops location sharing or cancels SOS. The interface gives understandable feedback.

## Thinking about the group interaction

Communication means getting a message to a friend. Coordination means agreeing what to do next, such as choosing a meeting point or deciding who waits. Cooperation means both people acting on that plan.

We considered location and timing too. Friends may be on opposite sides of a venue, there may be barriers between them, and a delayed message may no longer describe where someone is. That is why an arrow and a delivered message are only part of finding each other again.

## What the prototype supports

The physical prototype connects the Nayaka and Syifa bands. It does not support adding more friends, indoor positioning, walking routes or music vibration. The arrow does not turn with the wearer's wrist, and SOS does not contact emergency services. Larger groups are only simulated in the web version.
