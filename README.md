# Event camera experiments

The first project is a rotatable record of a hummingbird hovering at a feeder. Capture one short daylight visit with the LUCID Triton2 EVS, then make a viewer that lets you scrub through the wingbeats and rotate the trace to see how the motion unfolds in time.

The project is at the hardware-ordering stage. The list in [camera-order.txt](camera-order.txt) is based on the conversation, so check it against the boxes or receipts. In particular, confirm the lens model and which adapter you already own. The Nikon F lens needs a Nikon F-to-C-mount adapter. The USB-C Ethernet adapter is for the capture computer if it lacks a suitable Ethernet port.

## First capture

1. Connect the camera to the PoE output on the injector using the long LUCID M12-to-RJ45 cable. Connect the injector's data input to the computer using the short Cat6 patch cable. Use a Windows or Linux capture machine supported by LUCID.
2. Follow LUCID's setup guide to discover the camera and open a live preview. Move a high-contrast target in front of the lens, then save and replay a short raw recording. Arena SDK and Metavision with LUCID's HAL plugin are both documented options. Keep the native EVT 3.0 stream before exporting any preview video.
3. For the feeder shot, pick a daylight side view with a simple background and leave room in front of the feeding port. With the rig on the tripod, wiggle a high-contrast card where you expect the bird to hover and turn the manual focus ring until the moving edges look sharp. Start around f/4 in good daylight and adjust after seeing where the birds hover. The feeder was discussed, and purchase has not been confirmed.
4. Save a single pass with several visible wingbeats. Keep the raw recording and note the lens, aperture, camera settings, lighting, and approximate distance so you can reproduce the shot. A backlit insect indoors is a smaller experiment for getting capture and playback working if bird visits take time.

[LUCID setup guide](https://support.thinklucid.com/getting-started/) · [LUCID software downloads](https://thinklucid.com/downloads-hub/) · [Event formats and SDK options](https://thinklucid.com/tech-briefs/triton2-evs-explained-optimizing-event-based-imaging/) · [Feeder care and nectar recipe](https://nationalzoo.si.edu/migratory-birds/hummingbird-nectar-recipe)

## First viewer

- Decode events into pixel coordinates, timestamps, and polarity (brighter or darker).
- Plot a cropped clip as a rotatable point cloud with horizontal position, vertical position, and time as its three axes. Color the points by polarity. The third axis represents time, so a single camera is enough.
- Add a time slider with 1 ms slices as the starting view. At about 40 wingbeats per second, that gives roughly 25 slices per beat. Keep the original timestamps so the viewer can zoom into shorter intervals where enough events were captured.
- Call the first version done when a real clip shows several successive wing strokes and you can scrub through them or see the repeating pattern by turning the point cloud sideways. Body tracking to stabilize the view and automatic clip selection can come after that.

[Event point cloud example](https://rpg.ifi.uzh.ch/docs/CVPR18_Gallego.pdf#page=1) · [Hummingbird wingbeat measurements](https://escholarship.org/uc/item/0tx121f6)

## Other experiments discussed

- **Bench test.** Backlight a desk fan and measure the blade-pass frequency at two speed settings to check timing and playback.
- **Insects.** Record short backlit flybys and estimate wingbeat frequencies. Individual identification is an open question for later.
- **Owls.** Owls are regularly audible in the backyard. A dusk silhouette at a known gap or perch could yield a takeoff clip. A microphone could independently log calls alongside the event recordings.
- **Orbital lightning.** Falcon Neuro recorded lightning from the ISS. A published supplementary Lightning Set is a possible dataset for testing the same space-time viewer before the first hummingbird capture. Check the supplement's contents before planning around it.

[Falcon Neuro lightning results](https://www.frontiersin.org/journals/remote-sensing/articles/10.3389/frsen.2024.1436898/full) · [Lightning Set supplement listing](https://www.mdpi.com/1424-8220/25/21/6599#sec6-sensors-25-06599)
