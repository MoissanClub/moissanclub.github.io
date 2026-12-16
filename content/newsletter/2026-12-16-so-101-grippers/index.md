---
title: "Two SO-101 grippers, five objects: soft parallel jaws vs a rigid pivoting jaw"
date: 2026-12-16T09:00:00-08:00
slug: "so-101-grippers"
description: "We filmed 84 counted picks with the SO-101's standard gripper and the 3D-printed ParaFlex. What each one held, why, and what to try on your own arm."
author: "Moissan Club"
draft: false
---

Many of us in the club have an SO-101 arm. Its standard gripper has one fixed jaw and one jaw that swings on a pivot. We compared it with the [ParaFlex](https://github.com/FrederikHasecke/paraflex-gripper), an open-source gripper whose two soft fingers slide straight towards each other.

**Both grippers held a pen, an eraser and a blueberry every time. With the same straight-down pick, only the ParaFlex held a coin and a small nut.** If you own an SO-101, the reasons are useful whichever gripper you have.

## The two grippers

| | SO-101 standard | ParaFlex |
|---|---|---|
| How it closes | One jaw swings, one stays still | Both jaws slide together |
| Fingers | Hard printed plastic | Flexible TPU fins that bend around the object |
| Motor | STS3215 | The same STS3215, reused |

This type of standard gripper is called an *angular* or *pivoting-jaw* gripper. The ParaFlex is a *parallel-jaw* gripper.

## Results

A try counts as held if the object stayed in the jaws for 5 seconds after a 5 cm lift. Every held object also stayed in while the wrist rolled 20° each way.

| Object | Width | ParaFlex | Pivoting jaw | Pivoting jaw, on film |
|---|---|---|---|---|
| Coin, flat on the desk | 24 mm | **8 of 8** | **0 of 8** | Gripped, then slipped out early in the lift |
| Small nut, flat on the desk | 5.5 mm | **8 of 8** | **0 of 8** | The jaw passed over it |
| Pen | 14 mm | 8 of 8 | 8 of 8 | Held |
| Eraser | 25 mm | 11 of 11 | 8 of 8 | Held |
| Blueberry | 15 mm | 8 of 8 | 9 of 9 | Held, but flattened |
| **Total** | | **43 of 43** | **25 of 41** | |

We also aimed off-centre on purpose, by about 5 to 14 mm depending on the object. For each object, that did not change the result with either gripper.

## What happened, object by object

### The nut: the jaw swings over it

![The ParaFlex closes on a small nut and grips it, while the pivoting jaw closes above the nut and leaves it on the desk](nut.gif)

*Left: ParaFlex. Right: SO-101 standard gripper. Shown at 1.5x speed.*

A pivoting jaw moves in an arc, so its tip changes height as it closes. We measured that arc on the [official SO-101 simulation model](https://github.com/TheRobotStudio/SO-ARM100/tree/main/Simulation/SO101), with the gripper pointing straight down:

| Gap between the tips | Height of the moving tip compared with the fixed tip |
|---|---|
| 43 mm | Level |
| 23 to 30 mm | 1.7 mm **lower** |
| 9 mm | Level |
| 5 mm | 0.9 mm higher |
| Closed | 2.4 mm higher |

So the tip dips, then rises about 4 mm in the last part of the closing. A nut lying on a desk is only a few millimetres tall. On film, the tip rises and passes over it. The numbers come from the model, not from measuring our printed gripper.

### The coin: gripped, then lost

![Both grippers close on a coin. The ParaFlex lifts it, and it slips out of the pivoting jaw as the lift begins](coin.gif)

*Left: ParaFlex. Right: SO-101 standard gripper. Shown at 1.5x speed.*

The pivoting jaw did close on the coin's edge, but the coin slipped out as the lift began or within about 2 cm. Our best guess is that hard, rounded tips touch a thin edge at very small points and squeeze it out, while the soft fins bend and press on more of it. We did not measure the contact or the grip force.

### The blueberry: held is not the same as unharmed

![Both grippers close on a blueberry and lift it off the desk](blueberry-pick.gif)

*Left: ParaFlex. Right: SO-101 standard gripper. Both aimed 10 mm off-centre. Shown at 1.5x speed.*

![Two blueberries before and after seven picks. The ParaFlex berry looks unchanged and the pivoting-jaw berry has flattened sides](blueberry.jpg)

*Each gripper had its own berry. The lighting and the way the berries lie differ between the photos.*

Both grippers held the berry every time, and these tries used the same closing command. The pivoting jaw visibly flattened its berry from the first pick. The ParaFlex's berry showed no visible damage after seven. That is one berry each, so treat it as a hint.

We also crushed a practice berry with the standard gripper, by telling it to keep closing until something stopped it. That rule worked for the pen and the eraser. It is a bad rule for fruit.

### The pen and the eraser: both grippers held them

![Both grippers close on a pen and lift it off the desk](pen.gif)

*The pen, both aimed 10 mm off-centre. Left: ParaFlex. Right: SO-101 standard gripper. Shown at 1.5x speed.*

![Both grippers close on an eraser and lift it off the desk](eraser.gif)

*The eraser, both aimed 5 mm off-centre. Left: ParaFlex. Right: SO-101 standard gripper. Shown at 1.5x speed.*

These objects are taller than the coin and the nut, so the jaws can grip their sides above the desk. Even when the arm aimed off-centre, the closing jaws still caught them, and both grippers held on through the wrist roll.

## If you have an SO-101

**If you keep the standard gripper:**

- It did well on our pen and eraser, so there is no need to replace it for objects like those.
- For small, flat things, **try tilting the wrist** so that both tips touch the desk as the jaws meet. In the model, about 5° levels the tips at a 5 mm gap. We have not tested this on the arm.
- If you write scripted picks, allow for the arc. The moving tip is lowest at a gap of about 23 to 30 mm, so it can touch the desk before the fixed tip does.
- For soft objects, stop closing at a set width instead of closing until the motor stalls. Start wide and tighten a little at a time.

**If you want to try the ParaFlex:**

- It reuses your gripper motor. You print a body, a gear and two finger holders in PLA or PETG, and two fins in TPU 95A. You also need four M3 × 30 mm screws and four M3 nuts for the fins.
- Its author estimates under $20 for the printed parts and screws. The [build guide](https://github.com/FrederikHasecke/paraflex-gripper#build-it) has the files, print settings and photos of each step.
- **Recalibrate after fitting it.** It works with LeRobot's standard `so101_follower` type, but its range and wrist orientation are different.
- **Plan on recording new demonstrations.** The author warns that policies trained with the standard gripper will not transfer directly.
- It has trade-offs. The author lists a 50 mm opening, less holding force on heavy, rigid objects, and fins that wear out and need reprinting. We did not test heavy objects.

## How we tested

Each gripper was on its own SO-101, with a camera on the wrist to find the object and another at the side to film. For every try, the arm:

1. Moved above the object, opened the jaws about 45 mm wide and went straight down.
2. Closed, lifted 5 cm and held for 5 seconds.
3. Rolled the wrist 20° each way and put the object back.

For the coin, nut and blueberry, both grippers were told to close to 6.5 mm less than the object's width, or fully shut for the nut. Both motors had the same torque limit, 200 out of 1000.

Claude, an AI model, ran the arms and graded the tries from the film, with a person beside the arm throughout.

## What this does not show

- **It does not show that the standard gripper can't pick up a coin or a nut.** We tried one straight-down pick with one set of settings. We did not try tilting or a different squeeze.
- **It does not separate the two differences.** The ParaFlex is both parallel and soft. The arc fits what we saw with the nut, but we can't say which difference mattered for the coin or the berry.
- **The two setups were not identical.** We used two different arms, with test spots 4.5 cm apart. The coin and nut also ended up in different places after the pivoting jaw lost them.
- **The pen and eraser were closed on differently.** The pivoting jaw closed until it stopped, while the ParaFlex closed to a set width. We left out one earlier pen try, in which the pivoting jaw used a set width and dropped the pen during the wrist roll.
- **It is a small test.** There were 8 to 11 counted tries per object, with one gripper of each type, and nobody has graded the film a second time.

## Credits

The [ParaFlex](https://github.com/FrederikHasecke/paraflex-gripper) is by [Frederik Hasecke](https://github.com/FrederikHasecke). It builds on the [Norma Core parallel gripper](https://github.com/norma-core/norma-core/tree/main/hardware/pgripper) and the [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) soft fingers. The [SO-101](https://github.com/TheRobotStudio/SO-ARM100) is by The Robot Studio and Hugging Face.
