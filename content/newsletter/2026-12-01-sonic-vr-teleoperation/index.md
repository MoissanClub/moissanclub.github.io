---
title: "Experimenting with full-body VR teleoperation using SONIC"
date: 2026-12-01T09:00:00-08:00
slug: "sonic-vr-teleoperation"
description: "Lessons from SONIC VR teleoperation: interface, engineering harness, and process design; tracking and robot calibration; and logging for explanation and replay."
author: "Moissan Club"
draft: true
---

The idea of VR teleoperation is easy to picture: you move, the headset system estimates your pose, and the robot follows. [SONIC](https://arxiv.org/html/2511.07820v4) is NVIDIA’s learned controller for whole-body humanoid movement. After seeing [NVIDIA’s demos](https://nvlabs.github.io/GR00T-WholeBodyControl/tutorials/vr_wholebody_teleop.html#sonic-low-latency), we wanted to try it in simulation and on our 29-DoF Unitree G1. This was our first attempt to run a third-party whole-body control policy on the G1.

Three lessons stood out: design the interface, engineering harness (the checks, logging, and tooling around the policy), and operating process with as much care as the policy; calibrate the tracking setup as carefully as the robot; and log enough to explain and replay what happened.

The [labbook](https://github.com/davidwei/robotics-labbook) contains the experiment records and run logs; our [tested SONIC fork](https://github.com/MoissanClub/GR00T-WholeBodyControl/tree/20105809c6339ea1215542615e146f975c94081c) includes the interface, startup checks, and recording tools described below.

## Preparing the hardware

Reproducing NVIDIA’s setup meant finding the headset, using a compatible G1 configuration, and updating the onboard software.

The consumer PICO 4 is not listed in PICO’s [U.S. storefront](https://business.picoxr.com/us/pricing); its [consumer launch](https://www.qualcomm.com/news/onq/2022/10/snapdragon-xr2-powers-all-in-one-vr-headset-in-new-pico-4) covered markets in Europe and Asia. We used a borrowed PICO 4-family headset with two foot trackers. The [evidence points to a standard PICO 4](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/projects/pico-4-loan/README.md#L3-L11), but we could not confirm the exact variant.

On the robot side, we used our [29-DoF Unitree G1](https://www.unitree.com/g1/). NVIDIA’s released [SONIC checkpoints](https://huggingface.co/nvidia/GEAR-SONIC#model-checkpoints) output 29 joint commands. We also have a 23-DoF G1 in the lab, but it has [six fewer waist and wrist joints](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/gear_sonic_deploy/src/g1/g1_deploy_onnx_ref/include/robot_parameters.hpp#L90-L125) and would need an adaptation.

Our 29-DoF Unitree G1 arrived in early 2026 with JetPack 5. [NVIDIA’s deployment guide](https://nvlabs.github.io/GR00T-WholeBodyControl/getting_started/installation_deploy.html#prerequisites) requires JetPack 6 and TensorRT 10.7 for the G1’s onboard Orin. We followed [NVIDIA’s G1 flashing guide](https://nvlabs.github.io/GR00T-WholeBodyControl/references/jetpack6.html) to install JetPack 6.2 on its NVMe SSD and update the Orin NX module’s firmware. This meant opening the robot to access the onboard computer’s internal USB port and SSD.

![G1 with its back cover removed for the JetPack and firmware upgrade](g1-jetpack-upgrade.jpg)

*The G1 during the JetPack upgrade.*

## Experiments with SONIC

### 1. Simulation in MuJoCo

We used [XRoboToolkit](https://xr-robotics.github.io/) to stream the operator’s PICO pose estimates to an [Ubuntu workstation with RTX 5090 GPUs](https://randomtechtacks.substack.com/p/building-my-local-ai-workstation). The PC ran SONIC, which controlled the virtual G1 in [MuJoCo](https://mujoco.org/).

The simulated G1 largely reproduced what we had seen in NVIDIA’s demo: it followed the operator onto one leg and held its balance long enough to reach down and touch its ankle.

[![Simulated Unitree G1 holding a single-leg stance at 1:00](sonic-simulation-single-leg-1m00s.png)](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s)

*[Simulation ankle touch at 1:00](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s)**. The virtual G1 is on the monitor at left; the operator is on the right.*

### 2. First hardware session on the G1

Before trying full-body teleoperation, we first checked that SONIC could keep the G1 standing in planner mode’s idle state. In this mode, SONIC follows a planner-generated standing reference. With both feet on the floor and an overhead gantry ready to catch it in case of unexpected behavior, the robot [stood under its own weight](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-003.md#L3-L16) as expected.

After confirming the standing behavior, the operator pressed A and X together on the handheld controllers (A+X) to enter pose mode, where the reference comes from the operator’s tracked body movements. [Within half a second of the switch](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L3-L23), both knees tucked up and the robot’s feet lifted off the floor. Fortunately, the gantry caught it. This was a scary surprise.

[![First G1 hardware test showing the unexpected leg tuck](sonic-first-hardware-test.jpg)](https://www.youtube.com/shorts/q-WN1YZ3Zr0)

*[First hardware session: the unexpected leg tuck](https://www.youtube.com/shorts/q-WN1YZ3Zr0)**.*

We had recorded the G1’s joint angles during the leg tuck, but [hadn’t saved the pose PICO sent](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L16-L26) at that moment. Without that input, we could not definitively determine what caused the unexpected movement. NVIDIA’s [teleoperation guide](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/docs/source/user_guide/teleoperation.md#L75-L84) warns that PICO can get stuck reporting a seated pose. Other reports discuss matching the starting posture ([issue #107](https://github.com/NVlabs/GR00T-WholeBodyControl/issues/107#issuecomment-4246746293)) and a G1 folding when foot trackers were missing ([pull request #288](https://github.com/NVlabs/GR00T-WholeBodyControl/pull/288)). These reports pointed us toward the tracking input.

Based on this hypothesis, we added [recording at both ends of the pose conversion](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L181-L198): PICO’s raw tracked skeleton and the converted pose packets sent to SONIC. This would let us inspect the tracking output and the SONIC controller’s input separately.

With robot commands disabled, we ran an input-only tracking diagnostic while the [operator stood upright](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/experiments/EXP-20261029-001/experiment.yaml#L134-L149). PICO reported a frozen pose with deeply bent knees: [853 identical body-pose samples over about 15 seconds](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L209-L216), despite advancing timestamps. Six timestamp gaps exceeded 100 milliseconds, and the input validator rejected the capture. **Advancing timestamps don’t prove the tracking is live or correct. Before arming, check that the pose responds to the operator’s movement and matches their posture.** Incorrect lower-body tracking remains our working explanation for the leg tuck, not a confirmed cause.

### 3. Second hardware session with voice feedback

Before returning to hardware, we used what we learned in the first session to improve three parts of the control setup:

- **Interface.** We used the [G1’s head speaker](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/data_collection/text_to_speech.py#L93-L111) for spoken tracking, arming, and startup feedback, with [additional mode-switch and stop prompts in the dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L3-L14).

- **Engineering harness.** We added [raw and converted pose logging](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L187-L207) and a [startup gate](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/teleop/xr_preflight.py#L99-L169) for timely, changing pose data and an upright reported stance. Arming gives permission to start robot control; the gate [blocks arming and gives spoken warnings when tracking fails before startup](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2134-L2194).

- **Process.** We rehearsed the full controller sequence in a [dry run with robot commands disabled](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L10-L14) and [recalibrated the foot trackers whenever the headset came off](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67). For physical tests, we cleared the movement area and retained the [gantry, second operator, and local keyboard stop](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/runs/RUN-20261103-002.yaml#L16-L21).

#### Dry run

The operator was standing upright but heard the G1 report bent knees, and the system refused to arm. After recalibration, a [five-second window of tracking data](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L16-L29) showed nearly straight knees and pose estimates that were updating. The operator then [completed the controller sequence](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L10-L14): arm, start, enter pose mode, return to planner mode, and stop.

#### Physical tests

We started the recorder, waited for SONIC to finish loading, and enabled the PICO controls. The headset operator [completed one run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L8-L24): planner mode, pose mode, back to planner mode, then stopped.

We also tried standing on one leg and stepping onto a box. In the [hardware video](https://www.youtube.com/watch?v=zMs1vGvTikg), the G1 repeatedly hopped during these attempts. We did not see the steady single-leg stance from MuJoCo.

[![Second G1 hardware session with voice feedback](sonic-second-hardware-session.jpg)](https://www.youtube.com/watch?v=zMs1vGvTikg)

*[Hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg)**, including single-leg attempts at* *[1:17](https://www.youtube.com/watch?v=zMs1vGvTikg&t=77s)* *and* *[2:08](https://www.youtube.com/watch?v=zMs1vGvTikg&t=128s)**.*

After stopping SONIC, we [restored Unitree’s stock controller separately](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L45-L60), keeping the gantry in place.

## What we learned

### 1. Design the interface, engineering harness, and process together

We learned to give these parts of robot control as much attention as the policy itself.

#### Interface

Voice feedback helped the operator stay informed without returning to the terminal or removing the headset. Mode-change announcements helped during rehearsal; they were [not enabled during physical control](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2269-L2278). We plan to add them.

Button actions should tolerate imperfect presses and clearly confirm the accepted command. Our tested fork uses [A+B to arm, followed by a full button release; A+B+X+Y starts or stops the policy, and A+X switches between planner and pose modes](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2106-L2231).

#### Engineering harness

Our [startup gate](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/teleop/xr_preflight.py#L99-L169) caught unreliable input before arming and starting. It checked for timely, changing pose data and an upright reported stance; it did not prove that the tracked pose matched the operator. [Tracking-loss handling during motion remains unvalidated](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L69-L73).

The harness also needs to [start recording before control](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L47-L52), keep streams on a shared clock, and continue through shutdown and settling.

#### Process

A [dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#in-lab-dry-run-before-physical-execution) prepares the people as well as the software. Rehearse the full sequence with both operators, including the posture check and stop, whenever the interface changes. Calibrate the tracking setup before every run and [recalibrate the foot trackers whenever the headset comes off](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67).

### 2. Calibrate the tracking setup, not just the robot

Calibration must cover the whole teleoperation setup. Alongside the G1’s starting posture, check the headset, foot trackers, and the skeleton they report.

- **Robot.** We [checked the G1’s standing posture and visually aligned the operator’s pose with it](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.yaml#L25-L42), consistent with [NVIDIA’s starting-posture guidance](https://github.com/NVlabs/GR00T-WholeBodyControl/issues/107#issuecomment-4246746293).

- **Headset and trackers.** Calibrate the foot trackers and check that the reported skeleton matches the operator’s posture and responds to movement. In our dry run, [recalibration changed the reported knees from bent to nearly straight](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L16-L29).

### 3. Log enough to explain and replay what happened

We need to choose which streams to record and at what rate; logging too little left us unable to explain the leg tuck. For future runs, our test for “enough” is whether we could replay the inputs in simulation and explain what we saw. The [core records](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L50) are:

- Raw headset poses and controller button states.

- Converted poses, mode changes, and exact packets sent to SONIC.

- Robot commands and measured joint and base motion.

- Initial state and physical conditions.

- [Policy, code, and configuration versions](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/experiments/EXP-20261029-001/experiment.yaml#L16-L20).

- Planned actions, operator observations, and video linked to the run.

The fork includes [packet replay](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/replay_zmq_packet_capture.py#L14-L58) and a [MuJoCo environment](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/run_sim_loop.py#L1-L68), but we have [not yet demonstrated an end-to-end replay](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L218-L221).

The gantry may have altered the loading during the hardware balance attempts, but we did not measure its tension or synchronize video with joint data. Our records did not establish the cause of the difference from simulation. A better comparison would repeat the same tasks with documented physical conditions and aligned recordings.

## Next steps

We’re considering three further experiments:

**Compare SONIC with** **[SuperMimic](https://supermimic.github.io/)****.** SuperMimic [learns a dynamics model](https://arxiv.org/abs/2610.28480) to train its whole-body tracker. We’d give both controllers the same recorded leg lift in simulation and compare tracking accuracy and hold time. This would compare the controllers under matched simulated conditions. A later matched hardware trial would be needed to test how well either result transfers.

**Try SONIC on the 23-DoF G1.** We’d investigate the [changes needed](https://nvlabs.github.io/GR00T-WholeBodyControl/user_guide/new_embodiments.html) to the robot model, joint mapping, and control configuration, and whether the policy would need retraining. We’d begin in simulation with standing, bending both elbows, and lifting one leg.

**Try a Meta Quest Pro with XRoboToolkit.** We’ve used [XRoboToolkit’s Quest app](https://github.com/XR-Robotics/XRoboToolkit-Unity-Client-Quest) to [move two simulated arms](https://github.com/davidwei/robotics-labbook/blob/aa8d2b6b28e4ccedd6cbaffa9982ea5426174225/sessions/2026-11-16-quest-pro-xrobotoolkit-mujoco/session.md). We’d try SONIC’s [three-point interface](https://arxiv.org/html/2511.07820v4#S2.SS4), using the head and both wrists, before investigating the tracking needed for the full-body leg-lift task.

Thanks to the friend who lent us the PICO setup and to the second operator who helped with the physical tests.

If you’ve tried SONIC with another G1 configuration or VR headset, we’d like to compare notes at [Moissan Club](https://moissan.org/).

## References and lab notes

The links throughout the article point to the specific findings and code discussed. These are the main resources for exploring further:

- **SONIC:** [paper](https://arxiv.org/html/2511.07820v4), [code and documentation](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/README.md).

- **Our implementation:** [Moissan Club’s tested SONIC fork](https://github.com/MoissanClub/GR00T-WholeBodyControl/tree/20105809c6339ea1215542615e146f975c94081c).

- **Experiment records:** [October 30 hardware tests and tracking diagnostics](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md), [November 3 dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md), [November 3 physical tests](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md).

- **Lab procedure:** [rehearsal, physical execution, and recording](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md).

- **Videos:** [simulation ankle touch at 1:00](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s), [first hardware session](https://www.youtube.com/shorts/q-WN1YZ3Zr0), [hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg).
