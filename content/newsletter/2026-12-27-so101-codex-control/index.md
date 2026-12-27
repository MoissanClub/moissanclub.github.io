---
title: "From Words to Motion: SO-101 Codex Control 1.0.0"
date: 2026-12-27T00:45:00-08:00
slug: "so-101-codex-control-1-0-0"
description: "Control the SO-101 through a conversation with Codex, experiment in MuJoCo, and pair your iPhone or iPad with your Mac."
author: "Moissan Club"
draft: false
---

Hi friends,

What if controlling a robot arm were as simple as having a conversation?

We've been experimenting with a new way to operate the SO-101 using OpenAI Codex. Instead of programming individual joint movements, we can describe a task in natural language and have Codex work with the robot.

After several rounds of alpha and beta testing, we're excited to release **SO-101 Codex Control 1.0.0!**

## From simulation to the real world

The app offers two operating modes:

- **Simulation:** Experiment with a virtual SO-101 in MuJoCo.
- **Physical:** Connect a real SO-101, calibrate it using LeRobot, and interact with it through an embedded Codex session.

## Your iPad is now a robot controller

We've also developed an iPhone and iPad companion app. Using a six-digit pairing PIN, you can connect to your Mac and send instructions to the robot remotely.

The Mac handles the computation and hardware connections, while your mobile device becomes the control interface.

## Device compatibility

### Mac — macOS 13 Ventura or later

| Mac | Supported models |
|---|---|
| MacBook | 2017 |
| MacBook Air | 2018 and later |
| MacBook Pro | 2017 and later |
| Mac mini | 2018 and later |
| iMac | 2017 and later |
| iMac Pro | All models |
| Mac Pro | 2019 and later |
| Mac Studio | All models |

Both Intel and Apple silicon processors are supported.

### iPhone — iOS 16 or later

- iPhone X, XR, XS and XS Max
- iPhone 11, 12, 13, 14, 15, 16, 17 and 18 series
- iPhone Air
- iPhone SE (3rd generation)

iPhone Duo is currently unsupported.

### iPad — iPadOS 16 or later

- iPad (8th generation and later)
- iPad mini (6th generation and later)
- iPad Air (4th generation and later)
- iPad Pro 11-inch (all generations)
- iPad Pro 12.9-inch (3rd generation and later)
- iPad Pro 13-inch (all generations)

Liquid Glass is available on macOS, iOS and iPadOS 26 or later.

## Try it yourself

We've tested physical robot control and iPad pairing, and we're excited to see what the community builds with it.

The Mac application is available as a universal ZIP, and the iPhone and iPad companion is available as an Xcode project. The companion requires signing and installation through Xcode and a connection to the Mac on the same local network. Access to the private GitHub repository is currently required to download the release.

**[Download SO-101 Codex Control 1.0.0](https://github.com/porsche911-turbo/LeRobot-SO101-CODEX-control/releases/tag/1.0.0)**

More experiments, more robots, and more opportunities to turn ideas into working prototypes!
