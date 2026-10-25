[[Home]] · [[Design Process Overview]] · [[Evaluation and Iteration]] · [[Tradeshow and Submission]]

## Interview collection update

- All five interviews are now in one [26-page Interview Transcripts PDF](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/interview-transcripts.pdf).
- The individual interview documents, separate transcript and separate analysis file have been replaced by the combined PDF.
- README and wiki source links now use the combined document.

## Materials update

- The [promotional website](https://deco-3500-website-promo.vercel.app/), promotional video, usability-testing video, A2 poster and brochure are now linked from the [main README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md) and [[Promotional Materials]].
- The original videos and PDFs are stored in [promotional-materials/](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/promotional-materials/README.md), with image previews for browsing.
- The [testing summary](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/research-findings/team/usability-testing-summary.md) summarises the five-participant friend-finding feedback and the limits of the available session records.
- The wiki has a refreshed Home, navigation sidebar and updated final-material links. Project progress and team contributions are recorded below.

## Team coordination

We coordinated through WhatsApp and discussions in class. These summaries are based on our recollection and the Week 9 presentation.

## Week 9 progress presentation

### Progress presented

In Week 9, we presented our research findings, requirements, sketches, design frameworks and browser prototype. The interface demonstrated predefined messages, Find Friend and SOS navigation. Message delivery, friend direction, distance and Bluetooth behaviour were still simulated; the physical hardware had not yet been integrated.

### Tutor feedback and team response

Our tutor was concerned that Find Friend was still simulated, since it was one of our main features. The feedback was to start building and testing the real system. We explained that we planned to buy ESP32 round touch LCD boards for the final prototype.

After this feedback, we focused on getting the physical hardware and communication working. Nayaka mainly handled hardware and coding, with Serafina and Syifa helping. Amy focused on the video during this stage. Coordination continued through WhatsApp and in-class discussions.

## Week 12 progress

By Week 12, we had a working physical prototype using the ESP32 boards. Bluetooth supported the companion-page connection to a band, while the two configured bands communicated directly using ESP-NOW. Friend distance and direction used externally supplied coordinates rather than direct Bluetooth proximity measurement.

The bands had no built-in GPS or magnetometer. Distance and north-referenced direction were approximate and depended on the supplied coordinates and their reported accuracy. This limited the precision of friend-finding, particularly at short distances, and did not establish reliable tracking in a concert crowd.

We also had our promotional website, brochure, poster and videos. Serafina and Syifa created the promotional website and poster. Amy created the brochure. Amy created the video, and Serafina edited it. Nayaka mainly handled coding, hardware integration and deployment, with Serafina and Syifa assisting with hardware and coding.

See [[Prototype and Usage Guide]] for the implemented scope and [[Promotional Materials]] for the published artefacts.

## Project progress summary

| Area | Progress |
| --- | --- |
| User research | Five interviews in the combined PDF: Amy conducted Interviews 1 and 2, Serafina conducted Interview 3, Nayaka conducted Interview 4, and Syifa conducted Interview 5; supporting evaluations and analysis informed the design. |
| Requirements | Research-to-requirement mapping is documented in [[Experience Requirements]]. |
| Design | Earlier concept sketches developed into the wearable interface, friend colours, quick messages and companion message setup. |
| Functional prototype | The project progressed from a web simulation to a physical Nayaka/Syifa band pair, with Serafina and Syifa assisting Nayaka's hardware and coding work. |
| Location | Phone/browser coordinates support approximate north-referenced guidance, subject to accuracy and expiry checks. |
| Evaluation | Early concept/proxy walkthroughs, later usability materials, software tests and physical engineering checks are documented in [[Evaluation and Iteration]]. |
| Ethics | [[Ethical Considerations]] discusses location sharing, consent, inclusion, safety and research data. |
| Promotional materials | The promotional website, poster, brochure and videos are linked in [[Promotional Materials]]. |
| Submission | Wiki navigation and supporting materials are available; the Wiki does not record PDF export or Blackboard submission status. |

## Development progress

- Earlier phone-based concept representations developed into a code-built web wearable with navigable state and repeatable simulation controls.
- Real WebRTC signals were added in a separate browser panel; the documentation distinguishes them from BLE and simulated band interaction.
- The physical prototype now implements a fixed two-band ESP-NOW link and a companion page for saved presets.
- The October hardware audit records fixes for stale direction, repeated popups, owner validation, deployed routing and touch noise, followed by physical checks.
- The latest location-recovery work exposes fresh-fix retry, expiry and coarse laptop accuracy, rather than implying that Bluetooth pairing supplies location.

See the [commit history](https://github.com/terserahdehh/DesignProposal---DECO3500/commits/main/), [hardware audit](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md) and [location troubleshooting](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/LOCATION_TROUBLESHOOTING.md). These documents give more detail about the implementation and testing.

## Team contributions

This is how we divided the work. Some tasks overlapped, and we helped each other through WhatsApp and in-class discussions.

| Team member | Contributions |
| --- | --- |
| Amy | Interviews 1 and 2; proxy evaluation; brochure; video creation. After Week 9, Amy focused on the video. |
| Andhika Nayaka | Interview 4, research synthesis and early feedback; main responsibility for hardware, coding, technical integration and deployment. |
| Serafina | Interview 3; assistance with hardware and coding; promotional website and poster with Syifa; video editing. |
| Syifa Ananda | Interview 5; assistance with hardware and coding; promotional website and poster with Serafina. |
