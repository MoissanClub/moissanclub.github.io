---
title: "Cereb: wireless SO-101 teleop with no PC"
date: 2027-01-01T09:00:00-08:00
slug: "cereb-esp-now-teleop"
description: "We paired two SO-101 arms by radio (ESP-NOW), picked up an egg, and taught an arm a motion from a phone, with no PC. What works, what we measured, and how to try it on your own arms."
author: "Moissan Club"
draft: false
---

Many of us in the club have an SO-101. To make one move, you usually need a PC running lerobot, a USB servo adapter, and a cable to the arm. We built Cereb, open-source firmware for small ESP32 boards that take the adapter’s place. The same board can pair a leader arm with a follower arm by radio, so the two work on their own.

**Powered on with no PC, the follower copied the leader within a second or two of power-up, and kept copying it with the leader in a bedroom and the follower in the living room. On the bench, about 99.8% of the leader’s poses arrived.**

## See it work

### Teleop with no PC

Each board runs from its own arm’s servo power supply. Plug in both, and they pair by themselves. In each clip, the leader is on the left and the follower on the right.

![Plugging in the two arms' power; the follower moves to the leader's pose](1-power-on.gif)

*Power on: the follower moves slowly to the leader’s pose. 2x speed.*

![The leader moved by hand; the follower copies it](2-first-moves.gif)

*The leader moves freely by hand, and the follower copies it. 1.5x speed.*

![The follower picks up an egg and sets it down](3-egg.gif)

*An egg, picked up and set down whole. The grip force comes only from the hand on the leader. Real time.* The gripper is the [ParaFlex](https://github.com/FrederikHasecke/paraflex-gripper) from our [gripper comparison](https://moissan.org/newsletter/so-101-grippers/). [Full video, 22 s](https://youtu.be/7uW6UmKKwzk).

### Teach and replay from a phone

This needs one arm and one board. On the board’s web page, tap Record and move the arm by hand for up to 30 seconds. Tap Play, and the arm repeats the motion at the same speed.

![Recording a motion by hand, then the arm replaying it, with the phone page beside it](4-teach-replay.gif)

*Left: the arm. Right: the phone page. Shown at 4x speed.* [Full video, 43 s](https://youtu.be/mshcZwIXSrA).

## Cereb and ESP-NOW

[ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_now.html) is a radio protocol from Espressif, the maker of the ESP32 chip. Boards send short packets, up to 250 bytes, straight to each other by address. There is no router, no WiFi network to join and no connection to set up, so two boards can talk a moment after power-up. It uses the chip’s WiFi radio: 2.4 GHz on most ESP32s, and 5 GHz too on the ESP32-C5.

A packet can go two ways. **Unicast** goes to one board, which acknowledges it, and the sender retries if no acknowledgement comes. **Broadcast** goes to anyone listening, once, with no acknowledgement and no retry, much like UDP on a network. Cereb uses both: broadcast for high-throughput traffic, such as the stream of poses in paired mode, and unicast for critical messages that must get through, such as the servo bus traffic in wireless mode.

**Poses go by broadcast, on purpose.** The leader sends a fresh pose every 20 ms. If one is lost, the next one replaces it 20 ms later; retrying the lost pose would only deliver an older pose late, and take airtime from the newer one. So paired mode never waits for an acknowledgement, and the follower drops any pose older than the last one it applied. The cost: on a busy channel poses get lost rather than delayed, as the busy-channel table shows.

Every Cereb board runs the same firmware. A board on an arm is a Cereb Node; one that only plugs into the PC is a Cereb Hub. To choose what a board does, open its web page on a phone and set it to one of three modes:

| Mode | What it does | PC needed |
|---|---|---|
| Paired | A leader arm’s board sends its pose to the follower’s board 50 times a second, by broadcast | No |
| Wireless | A Hub on the PC’s USB carries the servo bus over the radio, by unicast; lerobot sees an ordinary serial port | Yes |
| Wired | The board is a plain USB servo adapter | Yes |

Here are the three modes with teleoperation as the example:

![Wired mode: each arm's Cereb Node is a USB servo adapter, and the PC running lerobot's teleoperate connects to both by USB](mode-1-wired.png)

![Wireless mode: a Cereb Hub on the PC's USB reaches each arm's Cereb Node over ESP-NOW; lerobot still sees serial ports](mode-2-wireless.png)

![Paired mode: the leader's Cereb Node sends poses to the follower's Cereb Node over ESP-NOW, with no PC. Optional: a Cereb Hub in monitor mode on a PC's USB only listens, and the PC records both arms' positions](mode-3-paired.png)

Detailed user guides in the repo: [wired](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/wired.md), [wireless](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/wireless-lerobot.md) and [paired](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/paired.md).

The boards are off the shelf: the [Seeed Bus Servo Driver Board for XIAO](https://www.seeedstudio.com/Bus-Servo-Driver-Board-for-XIAO-p-6413.html) with a XIAO ESP32-C3 or ESP32-C5, or the [Waveshare Bus Servo Driver HAT (A)](https://www.waveshare.com/bus-servo-driver-hat-a.htm). There is also an open-hardware carrier board of our own.

**A side use:** a Hub can also be the PC’s WiFi, as a dongle or a hotspot, at about 4-6 Mbit/s ([guide](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/usb-wifi.md)), handy as a second connection to other devices.

![The Cereb Hub as a PC's WiFi: in dongle mode it joins a router's network, in hotspot mode a phone joins the network it runs; both over the PC's USB](mode-4-usb-wifi.png)

## Results

All numbers are from bench runs recorded in the repo, October 2026 to January 2027. The leader sends 50 poses a second. A **delivered** pose is one that arrived, counted in January by a third board listening next to the follower, and in November by the follower.

**Paired mode, two arms, no PC (January 1, 2027):**

| Measure | Arms still | Leader moved by hand, from the side |
|---|---|---|
| Poses delivered | **99.93%** | **99.8-99.9%** |
| Pose arriving to the follower’s servo write | **0.37 ms** average, 0.67 ms worst | **0.37 ms** average, 1.5 ms worst |
| Longest gap between poses | 52 ms | 60 ms |
| Radio round trip, median | 1.1 ms | 1.1 ms |

From the leader moving to the follower’s servo getting the new goal takes **about 12 ms** on average, estimated from the parts, not measured end to end: about 10 ms is the average wait for the leader’s next read, every 20 ms; the rest is the radio (0.55 ms), the leader’s read (1 ms) and the servo write (0.37 ms).

**Paired mode with another board flooding the same 2.4 GHz channel (November 2026):**

| Share of airtime taken by the flood | Poses delivered | Longest gap between poses |
|---|---|---|
| none | 99.7-99.8% | 40 ms |
| about 25% | 99.2-99.9% | 41 ms |
| about 50% | 96.8-99.2% | 80 ms |
| about 75% | 94.4-99.1% | 84 ms |
| all of it | 15-29% | about 1 s |

Up to three quarters of the airtime taken, no gap between poses reached 100 ms. With the channel saturated, most poses were lost, but the two boards never lost their pairing.

**Wireless mode, with lerobot on a PC:** `lerobot-teleoperate` ran at **60 Hz with 0 errors**, on a quiet channel and with a simulated crowded room. Reading all six servos took about 3.2 ms (median) over the radio at its default 6 Mbit/s, between two ESP32-C5 boards. With Cereb’s streamed reads, lerobot’s reads returned in 0.5-1 ms.

## If you have an SO-101

**If you want to run two arms with no PC:**

- **Boards:** one per arm, no soldering. Either the [Seeed Bus Servo Driver Board for XIAO](https://www.seeedstudio.com/Bus-Servo-Driver-Board-for-XIAO-p-6413.html) ($5.90) with a [XIAO ESP32-C3](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) ($4.90; pick the pre-soldered version), about $11 an arm, or the [Waveshare Bus Servo Driver HAT (A)](https://www.waveshare.com/bus-servo-driver-hat-a.htm) ($18.99), which has its ESP32 on board. **For 5 GHz as well as 2.4 GHz,** fit the Seeed board with a [XIAO ESP32-C5](https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C5-p-6609.html) instead ($6.90, antenna included), about $13 an arm. Prices from the makers’ stores in December 2026, before shipping.
- **Calibrate once with lerobot** (`lerobot-calibrate`), using the board as the arm’s USB adapter. lerobot writes the calibration into the servos, and the board reads it from there.
- **Flash and set up:** flash each board with the [latest release](https://github.com/MoissanClub/Cereb/releases), join its `Cereb-XXXX` WiFi network from a phone, open `http://192.168.4.1`, and set one board to Leader and the other to Follower.
- **Clear the space around the follower** before power-up: it moves to the leader’s pose on its own.
- **Cereb selects the quietest channel automatically.** Paired mode’s broadcasts aren’t retried, so a busy WiFi network on or near the channel costs poses. Where all of 2.4 GHz is crowded, 5 GHz with ESP32-C5 boards avoids most of it.
- **Try not to stand between the two boards.** A person between them cost about 1% of poses; moving the leader from the side cost almost none.
- **Several pairs in one room:** give each pair its own group number in the settings.

Step by step: the [paired quickstart](https://github.com/MoissanClub/Cereb/blob/master/docs/quickstart/paired.md).

**If you use lerobot:**

- **Wired:** the board works as the USB servo adapter you have now.
- **Wireless:** add one more board on the PC’s USB as the Hub. See the [wireless quickstart](https://github.com/MoissanClub/Cereb/blob/master/docs/quickstart/wireless.md).
- **Cameras still plug into the PC.** Cereb carries the servo bus, not video.

## How we tested

1. **Still and moving** (January 1, 2027): leader on our carrier with a XIAO ESP32-C3, follower on our carrier with a XIAO ESP32-C5, firmware 0.9.0, 2.4 GHz channel 1 shared with 15 nearby networks. First 5 minutes with the arms still and nobody near, then the leader moved by hand for two 2-minute stretches, once standing between the arms and once to the side.
2. **Busy channel** (November 18, 2026): three boards about 30 cm apart. A third board broadcast 250-byte packets at set rates on the pair’s channel, from a quarter of the airtime to all of it. Channel 1 was also shared with three neighbouring WiFi networks. Each setting ran 60 s, twice. A fourth board listened in and timed the gaps between poses.
3. **lerobot** (October 19, 2026): `lerobot-teleoperate` with both arms in wireless mode through one Hub, 2 minutes on a quiet channel and 1 minute with a simulated crowded room (delays and losses added on the Hub).
4. **The egg, the house and teach and replay** (December 2026): each demo was filmed once, and we did not count successes or failures over repeated tries. The clips show that it can work, not how reliably.

The scripts and full tables are in the repo: [measurements](https://github.com/MoissanClub/Cereb/blob/master/docs/history/measurements.md) (“Paired mode, still and moving”, “Latency benchmark” and “Congested channel”).

Claude, an AI model, helped write Cereb’s firmware and ran the bench tests, with a person beside the arms. It also drafted this post.

## What this does not show

- **End-to-end delay with a moving arm.** The 12 ms figure adds up measured parts; we have not timed a moving leader against its follower.
- **Range.** The house test (one wall between the arms) had no numbers, and we did not measure range under load.
- **Other robots in paired mode.** Paired mode supports only the SO-101 so far, but other arms can easily be added by following the code framework.
- **Safety.** Cereb is not a safety device, has no emergency stop yet, and is not certified for use around people. Keep a hand on the power.

## Credits

Cereb is open source: firmware and PC tools under Apache-2.0, the carrier board under CERN-OHL-W 2.0, docs under CC BY 4.0, at [github.com/MoissanClub/Cereb](https://github.com/MoissanClub/Cereb). It builds on the [SO-101](https://github.com/TheRobotStudio/SO-ARM100) arm by The Robot Studio, [lerobot](https://github.com/huggingface/lerobot) by Hugging Face, whose calibration the boards follow, and Espressif’s [ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_now.html). The follower’s gripper is Frederik Hasecke’s [ParaFlex](https://github.com/FrederikHasecke/paraflex-gripper). Questions and results from your own arms are welcome in [Discussions](https://github.com/MoissanClub/Cereb/discussions).
