---
title: "Cereb: wireless SO-101 teleop with no PC"
date: 2027-01-01T09:00:00-08:00
slug: "cereb-esp-now-teleop"
description: "We paired two SO-101 arms by radio (ESP-NOW), picked up an egg, and taught an arm a motion from a phone, with no PC. What works, what we measured, and how to try it on your own arms."
author: "Moissan Club"
draft: false
---

Many of us in the club have an SO-101. To make one move, you usually need a PC running lerobot, a USB servo adapter, and a cable to the arm. We built Cereb, open-source firmware for small ESP32 boards that take the adapter’s place. The same board can pair a leader arm with a follower arm by radio, so the two work on their own.

**Powered on with no PC, the follower copied the leader within a second or two of power-up, and kept copying it with the leader in a bedroom and the follower in the living room. On the bench 99.9% of the leader’s poses arrived, with the leader still or moved by hand, and 98-99% with half the channel’s airtime taken by other traffic.**

[Watch the full 22-second clip](https://youtu.be/7uW6UmKKwzk).

## Cereb and ESP-NOW

[ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_now.html) is a radio protocol from Espressif, the maker of the ESP32 chip. Boards send short packets, up to 250 bytes, straight to each other by address. There is no router, no WiFi network to join and no connection to set up, so two boards can talk a moment after power-up. It uses the chip’s WiFi radio: 2.4 GHz on most ESP32s, and 5 GHz too on the ESP32-C5.

A packet can go two ways. **Unicast** goes to one board, which acknowledges it, and the sender retries if no acknowledgement comes. **Broadcast** goes to anyone listening, once, with no acknowledgement and no retry, much like UDP on a network. Cereb uses both: broadcast for high-throughput traffic, such as the stream of poses in paired mode, and unicast for critical messages that must get through, such as the servo bus traffic in wireless mode.

**Poses go by broadcast, on purpose.** The leader sends a fresh pose every 20 ms. If one is lost, the next one replaces it 20 ms later; retrying the lost pose would only deliver an older pose late, and take airtime from the newer one. So paired mode never waits for an acknowledgement, and the follower drops any pose older than the last one it applied. The cost: on a busy channel poses get lost rather than delayed, as the busy-channel table shows.

Every Cereb board runs the same firmware. To choose what a board does, open its web page on a phone and set it to one of three modes:

| Mode | What it does | PC needed |
|---|---|---|
| Paired | A leader arm’s board sends its pose to the follower’s board 50 times a second, by broadcast | No |
| Wireless | A second board on the PC’s USB carries the servo bus over the radio, by unicast; lerobot sees an ordinary serial port | Yes |
| Wired | The board is a plain USB servo adapter | Yes |

Here are the three modes with teleoperation as the example, a leader arm moved by hand and a follower arm copying it:

![Wired mode: each arm's Cereb board is a USB servo adapter, and the PC running lerobot's teleoperate connects to both by USB](mode-1-wired.png)

![Wireless mode: a Hub on the PC's USB reaches each arm's Cereb board over ESP-NOW; lerobot still sees serial ports](mode-2-wireless.png)

![Paired mode: the leader's board sends poses to the follower's board over ESP-NOW, with no PC. Optional: a monitor Hub on a PC's USB only listens, and the PC records both arms' positions](mode-3-paired.png)

Detailed user guides in the repo: [wired](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/wired.md), [wireless](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/wireless-lerobot.md) and [paired](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/paired.md).

The boards are off the shelf: the [Seeed Bus Servo Driver Board for XIAO](https://www.seeedstudio.com/Bus-Servo-Driver-Board-for-XIAO-p-6413.html) with a XIAO ESP32-C3 or ESP32-C5, or the [Waveshare Bus Servo Driver HAT (A)](https://www.waveshare.com/bus-servo-driver-hat-a.htm). There is also an open-hardware carrier board of our own.

**A side use, not about robots:** the board on a PC’s USB can also be the PC’s WiFi, either joining a network like a USB WiFi dongle or running a hotspot of its own. It is slow, about 4-6 Mbit/s each way because the USB link sets the limit, but handy when a PC needs a second WiFi connection: say, one to the internet for a coding agent, and one to a device under development. We tested it on Ubuntu and macOS ([guide](https://github.com/MoissanClub/Cereb/blob/master/docs/guides/usb-wifi.md)).

![The Hub as a PC's WiFi: in dongle mode it joins a router's network, in hotspot mode a phone joins the network it runs; both over the PC's USB](mode-4-usb-wifi.png)

## Results

All numbers are from bench runs recorded in the repo, October 2026 to January 2027. The leader sends 50 poses a second. A **delivered** pose is one that arrived, counted by a third board listening next to the follower.

**Paired mode, two arms, no PC (January 1, 2027):**

| Measure | Arms still | Leader moved by hand |
|---|---|---|
| Poses delivered | **99.93%** | **99.8-99.9%** |
| Pose arriving to the follower’s servo write | **0.37 ms** average, 0.67 ms worst | **0.37 ms** average, 1.5 ms worst |
| Longest gap between poses | 52 ms | 60 ms |
| Radio round trip, median | 1.1 ms | 1.1 ms |

From the leader moving to the follower’s servo getting the new goal takes **about 12 ms** on average, estimated from the parts, not measured end to end: about 10 ms is the average wait for the leader’s next read, every 20 ms; about 0.55 ms is the radio, half the median round trip; 0.37 ms is from arrival to the servo write; and the remaining 1 ms or so is allowed for the leader’s read.

**Paired mode with another board flooding the same 2.4 GHz channel (November 2026):**

| Share of airtime taken by the flood | Poses delivered | Longest gap between poses |
|---|---|---|
| none | 99.7-99.8% | 40 ms |
| about 25% | 99.2-99.9% | 41 ms |
| about 50% | 98.4-99.1% | 80 ms |
| about 75% | 94.4-99.1% | 84 ms |
| all of it | 15-29% | about 1 s |

Up to three quarters of the airtime taken, no gap between poses reached 100 ms. With the channel saturated, most poses were lost, but the two boards never lost their pairing, and the follower held still between poses.

**Wireless mode, with lerobot on a PC:** `lerobot-teleoperate` ran at **60 Hz with 0 errors**, on a quiet channel and with a simulated crowded room. Reading all six servos took about 3.2 ms (median) over the radio at its default 6 Mbit/s, between two ESP32-C5 boards. Over USB it took 3.3 ms, on a Waveshare HAT, so the two figures don’t compare radio with USB directly. With Cereb’s streamed reads, lerobot’s reads returned in 0.5-1 ms.

**5 GHz (ESP32-C5 boards):** with the PC’s own WiFi pushing about 100 Mbit/s each way on the same channel, round trips stayed under about 3 ms for 99% of packets. On 2.4 GHz, a quiet channel already gave about 8 ms.

## What happened, step by step

### Power on: the boards pair by themselves

Each arm’s board runs from that arm’s own servo power supply, so plugging in the two power cables is the whole setup. The boards find each other by radio within a second or two. The follower then moves slowly to the leader’s pose, which is how you can tell they paired.

![Plugging in the two arms' power; the follower moves to the leader's pose](1-power-on.gif)

*Plugging in the two arms’ power. Left: leader. Right: follower. Shown at 2x speed.*

### Moving the leader

The leader’s board turns its servos’ torque off, so the arm moves freely by hand. The follower’s board maps each pose through each arm’s own calibration, the same way lerobot does, so the two arms need not be calibrated identically.

![The leader moved by hand; the follower copies it](2-first-moves.gif)

*Left: leader, moved by hand. Right: follower. Shown at 1.5x speed.*

### The egg: a gentle grasp, by hand, through the radio

The follower carried the [ParaFlex gripper](https://github.com/FrederikHasecke/paraflex-gripper) from our [gripper comparison](https://moissan.org/newsletter/so-101-grippers/). It picked up an egg, carried it, and set it down whole. The grip force came only from how hard the leader’s gripper was squeezed by hand.

![The follower picks up an egg and sets it down](3-egg.gif)

*Left: leader. Right: follower with the ParaFlex gripper. Real time.*

### Across the house

We also ran the pair with the leader in a bedroom and the follower in the living room, one wall between them. The follower kept copying the leader. We did not measure delivery or delay in that test, so take it as a sign of range, not a number.

### Teach and replay from a phone

With one arm and one board, the board’s web page records a motion and plays it back. Tap Record, move the arm by hand for up to 30 seconds, and tap Stop. Tap Play, and the arm moves gently to where the motion started, then repeats it at the speed it was taught. Recordings stay on the board through power cuts.

![Recording a motion by hand, then the arm replaying it, with the phone page beside it](4-teach-replay.gif)

*Left: the arm. Right: the phone page. Shown at 4x speed.* [Full video, 43 s](https://youtu.be/mshcZwIXSrA).

### With lerobot

In wired mode, the board is a plain USB servo adapter, so lerobot works with it unchanged. In wireless mode, a second board on the PC’s USB carries the servo bus, and lerobot opens it like any serial port. Calibration, teleoperation and recording run unchanged. We ran `lerobot-teleoperate` this way at 60 Hz with no errors.

## If you have an SO-101

**If you want to run two arms with no PC:**

- **Boards:** one per arm, no soldering. Either the [Seeed Bus Servo Driver Board for XIAO](https://www.seeedstudio.com/Bus-Servo-Driver-Board-for-XIAO-p-6413.html) ($5.90) with a [XIAO ESP32-C3](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) ($4.90; pick the pre-soldered version), about $11 an arm, or the [Waveshare Bus Servo Driver HAT (A)](https://www.waveshare.com/bus-servo-driver-hat-a.htm) ($18.99), which has its ESP32 on board. **For 5 GHz as well as 2.4 GHz,** fit the Seeed board with a [XIAO ESP32-C5](https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C5-p-6609.html) instead ($6.90, antenna included), about $13 an arm. A quieter 5 GHz channel helps most where 2.4 GHz is crowded. Prices from the makers’ stores in December 2026, before shipping.
- **Calibrate once with lerobot** (`lerobot-calibrate`), using the board as the arm’s USB adapter. lerobot writes the calibration into the servos, and the board reads it from there.
- **Flash and set up:** flash each board with the [latest release](https://github.com/MoissanClub/Cereb/releases), join its `Cereb-XXXX` WiFi network from a phone, open `http://192.168.4.1`, and set one board to Leader and the other to Follower.
- **Clear the space around the follower** before power-up: it moves to the leader’s pose on its own.
- **Cereb selects the quietest channel automatically.** Paired mode’s broadcasts aren’t retried, so a busy WiFi network on or near the channel costs poses. Where all of 2.4 GHz is crowded, 5 GHz with ESP32-C5 boards avoids most of it.
- **Don’t stand between the two boards.** A person between them cost about 1% of poses; moving the leader from the side cost almost none. Either way, no gap between poses was longer than about 75 ms.
- **Several pairs in one room:** give each pair its own group number in the settings.

Step by step: the [paired quickstart](https://github.com/MoissanClub/Cereb/blob/master/docs/quickstart/paired.md).

**If you use lerobot:**

- **Wired:** the board works as the USB servo adapter you have now.
- **Wireless:** add one more board on the PC’s USB as the Hub; lerobot sees a serial port. See the [wireless quickstart](https://github.com/MoissanClub/Cereb/blob/master/docs/quickstart/wireless.md).
- **Cameras still plug into the PC.** Cereb carries the servo bus, not video.

## How we tested

1. **Still and moving** (January 1, 2027): leader on our carrier with a XIAO ESP32-C3, follower on our carrier with a XIAO ESP32-C5, firmware 0.9.0, 2.4 GHz channel 1 shared with 15 nearby networks. A third board next to the follower listened in and timed the gaps between poses; the follower’s board timed each pose from its arrival to the servo write. First 5 minutes with the arms still and nobody near, then the leader moved by hand for two 2-minute stretches, once standing between the arms and once to the side.
2. **Busy channel** (November 18, 2026): three boards about 30 cm apart. A third board broadcast 250-byte packets at set rates on the pair’s channel, from a quarter of the airtime to all of it. Channel 1 was also shared with three neighbouring WiFi networks. Each setting ran 60 s, twice. A fourth board listened in and timed the gaps between poses.
3. **lerobot** (October 19, 2026): `lerobot-teleoperate` with both arms in wireless mode through one Hub, 2 minutes on a quiet channel and 1 minute with a simulated crowded room (delays and losses added on the Hub).
4. **The egg, the house and teach and replay** (December 2026): each demo was filmed once, and we did not count successes or failures over repeated tries. The clips show that it can work, not how reliably.

The scripts and full tables are in the repo: [measurements](https://github.com/MoissanClub/Cereb/blob/master/docs/history/measurements.md) (“Paired mode, still and moving”, “Latency benchmark” and “Congested channel”).

Claude, an AI model, helped write Cereb’s firmware and ran the bench tests, with a person beside the arms. It also drafted this post.

## What this does not show

- **End-to-end delay with a moving arm.** The 12 ms figure adds up measured parts; we have not timed a moving leader against its follower, or compared paired mode with lerobot on a PC.
- **Range.** The house test had no numbers, and we did not measure range under load.
- **Other robots in paired mode.** Paired mode supports only the SO-101 so far, but other arms can easily be added by following the code framework.
- **Safety.** Cereb is not a safety device, has no emergency stop yet, and is not certified for use around people. Keep a hand on the power.

## Credits

Cereb is open source: firmware and PC tools under Apache-2.0, the carrier board under CERN-OHL-W 2.0, docs under CC BY 4.0, at [github.com/MoissanClub/Cereb](https://github.com/MoissanClub/Cereb). It builds on the [SO-101](https://github.com/TheRobotStudio/SO-ARM100) arm by The Robot Studio, [lerobot](https://github.com/huggingface/lerobot) by Hugging Face, whose calibration the boards follow, and Espressif’s [ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_now.html). The follower’s gripper is Frederik Hasecke’s [ParaFlex](https://github.com/FrederikHasecke/paraflex-gripper). Questions and results from your own arms are welcome in [Discussions](https://github.com/MoissanClub/Cereb/discussions).
