[[Home]] · [[Design Process Overview]] · [[Prototype and Usage Guide]] · [[Evaluation and Iteration]]

## Published exhibit materials

**[Promotional website](https://deco-3500-website-promo.vercel.app/)** · [Promotional video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/pulseband-promo.mp4) · [Usability-testing video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) · [A2 poster PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf) · [Brochure PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-brochure.pdf)

All materials are linked from the [main README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md) and displayed in [[Promotional Materials]].

## Exhibit goal

Let visitors experience the social interaction: one person sends a brief intention, another interprets it, and both decide how to reconnect. Every team member should be able to run the interaction and explain its purpose, research basis and limitations. The exhibit is a demonstration visitors can use, not only a narrated presentation.

## Two-user visitor scenario

**Before visitors arrive:** power and verify the Nayaka/Syifa pair; load short, non-sensitive presets; check both directions of receipt; clear test positions and messages; prepare the simulator fallback. Do not use a shared laptop fix to imply two moving wearers. Test the chosen network separately if using browser messaging.

| Step | Visitor interaction | What the team explains |
| --- | --- | --- |
| 1. Choose roles | Two visitors take Nayaka and Syifa's bands | These are fixed prototype identities, not attendee registration |
| 2. Briefly separate | Visitor A selects “Meet at our checkpoint” or another prepared intention and confirms | Messages are stored on the wristband; no wrist typing |
| 3. Receive | Visitor B identifies sender, reads the popup and dismisses it | ESP-NOW delivers to this paired band; receipt does not prove a person agreed |
| 4. Coordinate | Visitors agree who waits or moves; reverse sender/recipient roles | Shared interpretation is part of reconnection; structured replies are future work |
| 5. Inspect direction | With two independent usable phone fixes, show north-up bearing and quality; otherwise demonstrate labelled simulation/unavailable states | No GPS on band, no wrist correction, no safe-route calculation |
| 6. Recover | Show cancellation, uncertainty or peer-offline feedback | The concept must be understandable when information fails |
| 7. Ask and reflect | Ask how they interpreted the signal and what they would do next | Record de-identified feedback only with consent |

SOS is a peer alert demonstration; tell visitors it does not contact event staff. Use a safe stationary task and avoid distressing scenarios. If the physical setup is unavailable, two-browser WebRTC messaging can demonstrate actual sender–receiver signals with disclosed network requirements; the original four-person simulator provides contextual scenarios but is not proof of real group delivery.

## Example visitor pitch

Imagine you are enjoying a concert with your friends. Someone leaves to get water, another wants a break, and the crowd shifts. You try to call, but the music is too loud. You send a message, but it arrives late. Finding each other starts taking attention away from the performance.

PulseBand explores a simpler way to stay connected through those moments. It is a wearable for quick messages and friend guidance, designed around brief actions rather than typing on a small screen.

Our interviews described delayed messages, difficulty moving through crowds and reliance on one person to organise the group. That led us to focus on essential intentions and reconnection. Before the event, you prepare a few messages on the companion page and sync them to your band. At the event, you select one using Back, Next and OK.

Let's try it. One of you sends a meeting message; the other receives the sender's name, text and colour. Our two physical bands communicate directly over ESP-NOW within radio range. They do not need venue internet for that message exchange. The acknowledgement confirms receipt by the other band; it does not mean the person read or agreed with it.

Friend guidance uses fresh locations shared separately from each wearer's phone. The arrow and coloured ring show an approximate bearing from north and become more useful only when the reported location quality supports it. They are not a route through the crowd or a compass aligned to your wrist. When the locations expire or are too uncertain, the guidance disappears.

Our evaluations showed that information alone is not enough: friends still need to agree who moves and who waits. Consent, clearer responses and testing with two moving phone users are important next steps. PulseBand demonstrates how a small wearable can support brief communication while making its limits visible. What did you think the message asked you to do?

## A2 portrait poster

**Final poster:** [the A2 PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf) is now attached. The one-page portrait file is approximately 420 × 594 mm. The [brochure](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-brochure.pdf), [promotional video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/pulseband-promo.mp4), [usability-testing video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) and [promotional website](https://deco-3500-website-promo.vercel.app/) are also linked from Home and the main README. See [[Promotional Materials]] for previews.

## Assessment deliverables

The project documentation is accessible through the Wiki and the repository README:

- [[Design Process Overview]] explains the research, design decisions, development, evaluation and team contributions.
- [[Ethical Considerations]] discusses location sharing, consent, inclusion, safety and research data.
- [[Standup and Progress Records]] documents Week 9 and Week 12 progress, tutor feedback and coordination through WhatsApp and in-class discussions.
- The repository contains source code, setup and deployment instructions, research documents and promotional materials.

The brief requires PDF exports of the **Design Process Overview** and **Ethical Considerations**, together with a public repository link, to be submitted on Blackboard. Repo and Wiki access must be available to teaching staff. Blackboard provides the submission deadline and upload instructions.

This Wiki records the project documentation; it does not record whether the PDF export or Blackboard upload has been completed.
