[[Home]] · [[Design Process Overview]] · [[Prototype and Usage Guide]] · [[Evaluation and Iteration]]

## Published exhibit materials

**[Promotional website](https://deco-3500-website-promo.vercel.app/)** · [Promotional video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/pulseband-promo.mp4) · [Usability-testing video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) · [A2 poster PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf) · [Brochure PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-brochure.pdf)

All materials are linked from the [main README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md) and displayed in [[Promotional Materials]]. Added 19 October 2026.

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

## Draft pitch — about 2–3 minutes with a short interaction

Imagine you are enjoying a concert with your friends. Someone leaves to get water, another wants a break, and the crowd shifts. You try to call, but the music is too loud. You send a message, but it arrives late. Finding each other starts taking attention away from the performance.

PulseBand explores a simpler way to stay connected through those moments. It is a wearable for quick messages and friend guidance, designed around brief actions rather than typing on a small screen.

Our interviews described delayed messages, difficulty moving through crowds and reliance on one person to organise the group. That led us to focus on essential intentions and reconnection. Before the event, you prepare a few messages on the companion page and sync them to your band. At the event, you select one using Back, Next and OK.

Let's try it. One of you sends a meeting message; the other receives the sender's name, text and colour. Our two physical bands communicate directly over ESP-NOW within radio range. They do not need venue internet for that message exchange. The acknowledgement confirms receipt by the other band; it does not mean the person read or agreed with it.

Friend guidance uses fresh locations shared separately from each wearer's phone. The arrow and coloured ring show an approximate bearing from north and become more useful only when the reported location quality supports it. They are not a route through the crowd or a compass aligned to your wrist. When the locations expire or are too uncertain, the guidance disappears.

Our evaluations showed that information alone is not enough: friends still need to agree who moves and who waits. Consent, clearer responses and testing with two moving phone users are important next steps. PulseBand demonstrates how a small wearable can support brief communication while making its limits visible. What did you think the message asked you to do?

## A2 portrait poster

**Required size:** 420 mm × 594 mm, portrait, close-read conference style.

| Section | Content and visual evidence |
| --- | --- |
| Title and opportunity | PulseBand; quick communication and reconnection in loud, crowded concerts |
| Research | A few de-identified findings and source references, including delayed messages and light ambiguity |
| Core experience | Annotated real band/companion images and a short sender–receiver scenario |
| Design process | Earlier concept, proxy feedback, functional pair and resulting changes |
| Evaluation | Consolidated finding → change table; distinguish user evidence and engineering checks |
| Social/mobile contribution | Awareness, interpretation, coordination and location context |
| Limitations and ethics | Fixed pair, approximate north-up phone guidance, peer-only SOS, voluntary sharing |
| Access | Verified prototype/repository links and a tested QR code when final URLs/access are ready |

Use actual screenshots and photos. Do not present a rendered concept image as a physical-device photo. See [[Design Process Overview]] for the earlier concept image and [[Evaluation and Iteration]] for the findings table.

**Final poster:** [the supplied A2 PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-a2-poster.pdf) is now attached. The one-page portrait file is approximately 420 × 594 mm. The [brochure](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/documents/pulseband-brochure.pdf), [promotional video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/pulseband-promo.mp4), [usability-testing video](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/videos/usability-testing.mp4) and [promotional website](https://deco-3500-website-promo.vercel.app/) are also linked from Home and the main README. See [[Promotional Materials]] for previews.

## Submission completion checklist

- [x] Linked wiki home and documentation structure.
- [x] Design Process Overview and dedicated Ethical Considerations wiki pages.
- [x] Research synthesis, requirements, prototype scope/usage and evaluation synthesis.
- [x] Week 9 presentation and tutor feedback summary, Week 12 progress, and team coordination records in [[Standup and Progress Records]].
- [ ] Add full method, prototype/version, task outcomes and iteration status for the supplied five-participant testing evidence; see [the summary](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-summary.md).
- [ ] Check outdoor direction with two independent phones, or disclose the unverified scope at exhibit.
- [x] Attach final A2 portrait poster and produced promotional materials.
- [ ] Attach current de-identified screenshots/photos and publish appropriate local verification evidence.
- [x] Document team-confirmed contributions in [[Standup and Progress Records]] and [[Design Process Overview]].
- [ ] Confirm the team name used for submission.
- [x] Link wiki, poster, promotional files and prototype from the root README.
- [x] Document WhatsApp and in-class discussions as the team's coordination channels.
- [ ] Review research data and credentials, then arrange public repository and staff-accessible wiki as required by the brief.
- [ ] Export Design Process Overview + Ethical Considerations into **TeamName_3DesignPrototype.pdf**.
- [ ] Submit the repository URL and PDF by **3pm Monday, Week 13**.

Use the course calendar/Blackboard to establish the exact Week 13 date. This page does not guess a calendar date from the week number. The PDF, poster and exhibit remain separate deliverables; creating the wiki does not establish that those submissions are complete.
