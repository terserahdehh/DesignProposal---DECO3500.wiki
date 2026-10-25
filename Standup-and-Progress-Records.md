[[Home]] · [[Design Process Overview]] · [[Evaluation and Iteration]] · [[Tradeshow and Submission]]

## Interview collection update

**Record type:** documentation update from the supplied combined interview document, not a meeting record.

- All four interviews are now in one [23-page Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf).
- The individual interview documents, separate transcript and separate analysis file have been replaced by the combined PDF.
- README and wiki source links now use the combined document.

## Materials update

**Record type:** documentation update from the supplied final artefacts, not a meeting record.

- The [promotional website](https://deco-3500-website-promo.vercel.app/), promotional video, usability-testing video, A2 poster and brochure are now linked from the [main README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md) and [[Promotional Materials]].
- The supplied original videos and PDFs are stored in [promotional-materials/](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/README.md), with image previews for browsing.
- The [testing summary](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-summary.md) records the website's five-participant claim and the reported direction/proximity findings, while identifying missing session details.
- The wiki has a refreshed Home, navigation sidebar and updated final-material links. Project progress and team contributions are recorded below.

## Team coordination

The team coordinated through WhatsApp and discussions in class. The following Week 9 and Week 12 summaries were reconstructed from the team's recollection and the supplied Week 9 presentation.

## Week 9 progress presentation

### Progress presented

The team presented the PulseBand concept, research-to-requirement mapping, early sketches, interaction frameworks and a browser-based wearable interface. The interface demonstrated predefined messages, Find Friend and SOS navigation. Message delivery, friend direction, distance and Bluetooth behaviour were still simulated; the physical hardware had not yet been integrated.

### Tutor feedback and team response

The tutor was concerned that friend-finding, a main feature of the project, was still simulated. The team was encouraged to begin implementing and testing the real system. The team explained its plan to purchase ESP32 round touch LCD boards for the final prototype.

Following this feedback, the team prioritised physical hardware integration and real communication. Nayaka mainly handled hardware and coding, with Serafina and Syifa helping. Amy focused on the video during this stage. Coordination continued through WhatsApp and in-class discussions.

## Week 12 progress

By Week 12, the project had progressed from the browser simulation to a physical ESP32 prototype. Bluetooth supported the companion-page connection to a band, while the two configured bands communicated directly using ESP-NOW. Friend distance and direction used externally supplied coordinates rather than direct Bluetooth proximity measurement.

The bands had no built-in GPS or magnetometer. Distance and north-referenced direction were approximate and depended on the supplied coordinates and their reported accuracy. This limited the precision of friend-finding, particularly at short distances, and did not establish reliable tracking in a concert crowd.

The team also had a promotional website, brochure, poster and video materials. Serafina and Syifa created the promotional website and poster. Amy created the brochure. Amy and Serafina worked on the video, with Serafina handling editing. Nayaka mainly handled coding, hardware integration and deployment, with Serafina and Syifa assisting with hardware and coding.

See [[Prototype and Usage Guide]] for the implemented scope and [[Promotional Materials]] for the published artefacts.

## Project progress summary

| Area | Progress |
| --- | --- |
| User research | Four interviews in the combined PDF: Amy conducted Interviews 1 and 2, Serafina conducted Interview 3, and Nayaka conducted Interview 4; supporting evaluations and analysis informed the design. |
| Requirements | Research-to-requirement mapping is documented in [[Experience Requirements]]. |
| Design | Earlier concept sketches developed into the wearable interface, friend colours, quick messages and companion message setup. |
| Functional prototype | The project progressed from a web simulation to a physical Nayaka/Syifa band pair, with Serafina and Syifa assisting Nayaka's hardware and coding work. |
| Location | Phone/browser coordinates support approximate north-referenced guidance, subject to accuracy and expiry checks. |
| Evaluation | Early concept/proxy walkthroughs, later usability materials, software tests and physical engineering checks are documented in [[Evaluation and Iteration]]. |
| Ethics | [[Ethical Considerations]] discusses location sharing, consent, inclusion, safety and research data. |
| Promotional materials | The promotional website, poster, brochure and videos are linked in [[Promotional Materials]]. |
| Submission | Wiki navigation and supporting materials are available; PDF export and Blackboard submission must be checked separately. |

## What changed according to repository evidence

- Earlier phone-based concept representations developed into a code-built web wearable with navigable state and repeatable simulation controls.
- Real WebRTC signals were added in a separate browser panel; the documentation distinguishes them from BLE and simulated band interaction.
- The physical prototype now implements a fixed two-band ESP-NOW link and a companion page for saved presets.
- The October hardware audit records fixes for stale direction, repeated popups, owner validation, deployed routing and touch noise, followed by physical checks.
- The latest location-recovery work exposes fresh-fix retry, expiry and coarse laptop accuracy, rather than implying that Bluetooth pairing supplies location.

See the [commit history](https://github.com/terserahdehh/DesignProposal---DECO3500/commits/main/), [hardware audit](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md) and [location troubleshooting](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/LOCATION_TROUBLESHOOTING.md). These show implementation activity; they do not substitute for meeting decisions or user evaluation.

## Team contributions

The team confirmed the following division of work. Responsibilities overlapped, with collaboration coordinated through WhatsApp and in class.

| Team member | Contributions |
| --- | --- |
| Amy | Interviews 1 and 2; proxy evaluation; brochure; video work. After Week 9, Amy focused on the video. |
| Andhika Nayaka | Interview 4, research synthesis and early feedback; main responsibility for hardware, coding, technical integration and deployment. |
| Serafina | Interview 3; assistance with hardware and coding; promotional website and poster with Syifa; video work with Amy and video editing. |
| Syifa Ananda | Assistance with hardware and coding; promotional website and poster with Serafina. |
