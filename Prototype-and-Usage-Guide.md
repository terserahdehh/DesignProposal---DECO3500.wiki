[[Home]] · [[Experience Requirements]] · [[Evaluation and Iteration]]

## Open the experience

[Promotional website](https://deco-3500-website-promo.vercel.app/) · [Interactive web prototype](https://pulseband-steel.vercel.app/) · [Physical-band companion](https://pulseband-steel.vercel.app/phone) · [Videos, poster and brochure](Promotional-Materials)

The [main README](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/README.md) provides the visual overview. The original detailed setup and Vercel deployment instructions are preserved in the [development guide](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/docs/DEVELOPMENT.md).

## Choose the demonstration

| Version | Real interaction | Simulation and limits |
| --- | --- | --- |
| Original web wearable | Navigation, local state and visual feedback | Four identities; friend proximity, direction, battery and group delivery are simulated |
| Browser connection panel | Encrypted WebRTC signals between one pair of browser peers | Requires network; manual invitation/reply; no TURN relay; separate from band controls |
| Physical Bluetooth panel | BLE GATT writes and notifications with one compatible peripheral | A write alone does not prove a friend received a message; browsers cannot act as BLE peripherals |
| Physical ESP32 pair with /phone | Nayaka–Syifa ESP-NOW messages, presets in flash, incoming popups, peer acknowledgements; phone configuration over BLE or USB bridge | Fixed pair; range-dependent; LCD colour cues, no attached vibration motor |
| Physical Find Direction | Distance and north-up bearing calculated from two independent fresh phone fixes | Approximate phone-location guidance; no indoor positioning, wrist compass or safe route |

## Run the web prototype

From a local checkout of the repository:

~~~bash
cd prototype
npm ci
npm run web
~~~

Open the local URL printed by Expo. The hardware guide uses **http://localhost:8081/phone** for companion setup. For the deployed companion, open **https://pulseband-steel.vercel.app/phone**. No real login is required. Web identities and local nicknames are testing labels; they do not authenticate people.

### Original wearable simulation

Choose your wearer identity on the selection screen. OK opens the band menu; Back/Next browse options and friends. Find Friend opens a simulated finding screen. Use the separate prototype controls to simulate walking, direction changes, weak connection, incoming messages, disconnected friends and low battery. These controls do not drive the physical bands.

For a quick signal, choose the message and confirm with OK. The result shows the simulated connected recipients. To demonstrate SOS, open the red triangle and press OK three separate times; Back or Next cancels. ArrowLeft, ArrowRight and Enter also operate band navigation when a form/control is not focused.

### Real two-browser messaging

1. On the first browser choose a wearer and open **Browser connection · Network**. Press **Create invitation**.
2. Share that code privately with the intended peer. On their browser choose a different wearer, paste it and press **Accept invitation & create reply**.
3. Return the reply to the first browser; paste it and press **Finish connecting**.
4. Wait until both show **CONNECTED** and the other's name. Use the signal controls in that panel, taking turns as sender and recipient.
5. Disconnect when finished. Refreshing, switching identity or disconnecting requires new pairing codes.

A received state means the peer application acknowledged the signal, not that a person read it. Browser pages do not exchange these messages through Bluetooth. Restrictive networks can prevent WebRTC connection; no TURN relay is configured. Do not promise operation without internet or on every campus network.

## Physical two-band demonstration

Both configured bands must be powered and within radio range. The physical firmware is assigned to **Nayaka** and **Syifa**. A third board or another browser does not automatically join the pair.

1. Tap the on-screen **OK** to open the menu. Use **<** and **>** to browse Find Direction and saved messages.
2. Choose a saved message with OK. The confirmation names the other band. Confirm with OK or cancel with <.
3. The receiving band shows the sender, message and sender-coloured indicator: Nayaka purple, Syifa yellow. Tap the popup or a band button to dismiss it.
4. Interpret **Received by band** as a device acknowledgement. **Delivery unconfirmed** or **Peer offline** does not establish receipt.
5. For the prototype peer SOS, open the red triangle and press OK three separate times. < or > cancels. Festival staff and emergency services are not contacted.

The watch's controls and coloured indicators are drawn on the round LCD. BOOT/RESET are board controls, not interface navigation. There is no attached haptic motor or external notification LED system.

## Prepare custom presets

At /phone, choose the wearer, then a connection method:

- **Direct Bluetooth:** on the hosted HTTPS page, use a compatible Chromium browser, such as Android Chrome. Connect the matching PulseBand-Nayaka or PulseBand-Syifa. The page checks firmware ownership before enabling configuration. Ordinary iPhone browsers do not support this flow.
- **USB bridge:** plug the bands into the computer running the local Python bridge. Choose USB bridge and use http://localhost:8787 on that computer. Hosted pages default to Direct Bluetooth; choose USB explicitly when required.

~~~bash
# From the repository root, one-time environment setup:
python3 -m venv hardware/.venv
hardware/.venv/bin/python -m pip install -r hardware/requirements.txt

# For a local Expo page:
hardware/.venv/bin/python hardware/bridge.py

# Instead, for the deployed page:
hardware/.venv/bin/python hardware/bridge.py --allow-origin https://pulseband-steel.vercel.app
~~~

Run only the bridge command appropriate to the current page. Vercel hosts the frontend; it does not run the USB bridge or access USB devices. On a phone, localhost refers to the phone itself. See the [hardware quick start](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/QUICK_START.md) for supported setup and recovery.

Use **Load from band** to import its saved list. If it differs from the browser list or there is an unfinished draft, the replacement dialog lets you keep or replace browser messages. Add, edit, delete and preview locally; then press **Sync**. Saving in the browser alone does not update firmware. Successful sync is reported after the selected band's acknowledgement. Presets survive restart. The limit is **8 messages × 40 printable ASCII characters**; emoji are unsupported.

### Text and image editor scope

The companion now supports **Add text** and **Add image**, with image selection, black-and-white preview, captions, replacement and deletion in this browser. The installed watches remain text-only. **Sync text only** transfers the text entries while keeping images in the browser; **Clear text list** explicitly empties the band's text list if only images remain. Images do not transfer to the installed firmware. See the [hardware quick start](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/QUICK_START.md).

## Find Direction and location control

Each wearer must connect their **own phone** to their **own band** and explicitly share its location. Sharing one laptop's fix with both bands cannot locate two independently moving people.

Choose **Share location once** or **Keep location updated**. Bluetooth connection does not grant location permission; the browser and OS need separate location access. Keep the page visible and device awake. The current automatic mode requests fresh fixes every 20 seconds and retries on returning to the page; fixes expire after 60 seconds.

Open **Find Direction** on the band. Its arrow and quarter-ring use bearing measured clockwise from north, with approximation and position uncertainty displayed. Use a phone compass to orient yourself. The quarter-ring is the other friend's colour and becomes brighter when closer. It is a direct bearing, not a walking route. Stop to check it and use venue signage and safe paths.

Expired fixes, offline peers and overlapping/uncertain position estimates suppress guidance. Laptop fixes can be coarse or identical. Real outdoor two-phone movement has not been established by the reviewed audit. Do not present a successful demo-coordinate test as real GPS validation.

**Stop sharing location** stops browser updates and requests clearing the band's fix. If acknowledgement fails, clearing is unconfirmed; the last fix expires. Switching owner/transport or disconnecting stops updates, but does not guarantee immediate removal of the previous band's last fix. Development coordinates are explicitly labelled **SIMULATED LOCATION**.

## Code responsibilities

| File or directory | Responsibility |
| --- | --- |
| [prototype/App.js](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/prototype/App.js) | Entry point, /phone selection, local identity, simulator state, feedback and separate transport panels |
| [prototype/utils/simulation.js](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/prototype/utils/simulation.js) | Navigation state machine, simulated delivery, incoming overlays, connection and proximity scenarios |
| [prototype/screens/PhoneScreen.js](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/prototype/screens/PhoneScreen.js) | Owner-specific preset editing, acknowledged sync/load, location controls and live band status |
| prototype/utils/browserLink.js | Real browser peer connection and signals |
| prototype/utils/bluetooth.js | Original one-byte BLE signal peripheral contract |
| prototype/utils/phoneBluetooth.js and bandBridge.js | Companion JSON transport over Bluetooth or local USB bridge |
| prototype/utils/locationSharing.js and locationFix.js | Fresh device fixes, retry behaviour and input validation |
| [hardware/src/main.cpp](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/src/main.cpp) | Physical display, completed touch gestures, presets, ESP-NOW, acknowledgements, BLE and location guidance |
| [hardware/bridge.py](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/bridge.py) | Local USB serial-to-HTTP companion service |
| prototype/tests and hardware/tests | Software and regression checks; physical verifiers have separate scopes |

## Verification

~~~bash
npm --prefix prototype test
npm --prefix prototype run build
npm --prefix prototype run test:ui
python3 -m unittest discover -s hardware/tests -v
~~~

These are repeat-validation instructions; writing this wiki did not rerun the code or access physical devices. Existing results and their limitations are summarised in [[Evaluation and Iteration]] and the [October audit](https://github.com/terserahdehh/DesignProposal---DECO3500/blob/main/hardware/AUDIT-2026-10-12.md).
