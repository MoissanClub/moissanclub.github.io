---
title: "Running NVIDIA SONIC VR teleoperation on a Unitree G1"
date: 2026-12-01T09:00:00-08:00
slug: "sonic-vr-teleoperation"
description: "Setup notes, lessons beyond the model, and open questions from our simulation and hardware experiments."
author: "Moissan Club"
draft: true
---

VR teleoperation is easy to picture: you move, the headset estimates your pose, and the robot follows. After seeing [NVIDIA’s SONIC demos](https://nvlabs.github.io/GR00T-WholeBodyControl/tutorials/vr_wholebody_teleop.html#sonic-low-latency), we tried its [learned whole-body controller](https://arxiv.org/html/2511.07820v4) in simulation and on our 29-DoF Unitree G1—our first third-party whole-body policy on the robot.

Our strongest lessons concerned the system around the policy: interface, engineering harness (checks, logging, and tooling), and operating process. Calibration must cover the operator’s side as well as the robot, and logs must support explanation and replay. The [public labbook](https://github.com/davidwei/robotics-labbook) contains the full records.

## Setup at a glance

- **Tracking:** borrowed [PICO 4-family headset, system 5.20/Android 10](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/projects/pico-4-loan/README.md#L3-L12), with two ankle motion trackers. The exact headset variant was unconfirmed; tracker firmware was not recorded.
- **XRoboToolkit:** [PICO client 1.1.1 (SDK29), PC Service 1.0.0](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/ideas/IDEA-20261027-002/g1-29-sonic-setup.md#L117-L131), with Head + Controller, Data/Control Send, and Full Body high-accuracy tracking.
- **Simulation host:** [Ubuntu 24.04.5 workstation, two RTX 5090s, TensorRT 10.13.3.9](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/ideas/IDEA-20261027-002/g1-29-sonic-setup.md#L61-L80), running SONIC and MuJoCo.
- **Hardware host:** [G1’s onboard Orin NX computer (PC2)](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L9-L46), running XRoboToolkit and SONIC with JetPack 6.2 and TensorRT 10.7.
- **Models and code:** hardware used SONIC’s [low_latency encoder/decoder, matching configuration, and V2 planner](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/evidence.json#L103-L121). The recorded simulation rehearsal used [release models](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/ideas/IDEA-20261027-002/g1-29-physical-plan-20261028.md#L278-L305); the November 3 voice workflow used [our fork at 20105809](https://github.com/MoissanClub/GR00T-WholeBodyControl/tree/20105809c6339ea1215542615e146f975c94081c).

Use the linked artifact hashes to identify the model files; a fork commit alone does not pin the downloaded checkpoint.

PICO streamed over Wi-Fi to XRoboToolkit on the host. The [PICO manager](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/docs/source/tutorials/vr_wholebody_teleop.md#L63-L78) converted the skeleton into pose references and sent them to SONIC over ZMQ; SONIC exchanged commands and feedback with MuJoCo or the G1 through DDS.

For checking a reproduction, our logs show about [72 Hz PICO input and 31–33 Hz POSE output on hardware, versus 48–50 Hz in simulation](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L3-L14). These are observed rates across different deployments and checkpoint variants, not acceptance thresholds or an explanation of the balance difference below.

## Preparing the hardware

We borrowed the headset because the consumer PICO 4 was [not listed in PICO’s U.S. storefront](https://business.picoxr.com/us/pricing). The released [SONIC checkpoints](https://huggingface.co/nvidia/GEAR-SONIC#model-checkpoints) target 29 joints; our other, 23-DoF G1 needs adaptation.

Our G1 arrived with JetPack 5. Following [NVIDIA’s flashing guide](https://nvlabs.github.io/GR00T-WholeBodyControl/references/jetpack6.html), we installed JetPack 6.2 on the NVMe SSD and updated the Orin NX module’s firmware. This required opening the robot to access its internal USB port and SSD.

![G1 with its back cover removed for the JetPack and firmware upgrade](g1-jetpack-upgrade.jpg)

*The G1 during the JetPack upgrade.*

## Practical checklist

Our physical tests used a [cleared movement area, gantry catch, second operator, local keyboard stop (O), and facility E-stop](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/runs/RUN-20261103-002.yaml#L16-L21).

- **Wait for initialization.** Start recording, wait for SONIC’s “Init Done,” then enable the PICO manager. [Early controller events prevented our first November 3 launch from starting control](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L8-L11).
- **Check the pose before every arm.** With robot commands disabled, confirm that the reported skeleton [matches the operator’s posture](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L23-L26) and [follows a simple movement](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#rehearse-the-operator-workflow-in-simulation).
- **Recheck after reconnecting.** Advancing timestamps can accompany [frozen tracking](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L209-L216) (see below).
- **Keep both foot trackers connected.** [Recalibrate whenever the headset comes off](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67). An [upstream report](https://github.com/NVlabs/GR00T-WholeBodyControl/pull/288) describes a G1 folding when trackers were missing.
- **Plan the handover.** Stopping SONIC [does not restore Unitree’s stock controller automatically](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L45-L60). Keep the gantry in place and verify restoration separately.
- **Record through shutdown.** Keep capture running through [stop and the post-stop observation window](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L52).

## Experiments with SONIC

### 1. Simulation in MuJoCo

The simulated G1 followed the operator onto one leg and held its balance long enough to reach down and touch its ankle, largely reproducing what we had seen in NVIDIA’s demo.

[![Simulated Unitree G1 holding a single-leg stance at 1:00](sonic-simulation-single-leg-1m00s.png)](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s)

*[Simulation ankle touch at 1:00](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s). The virtual G1 is on the left; the operator is on the right.*

### 2. First hardware session

We first checked planner mode’s idle state, where SONIC follows a planner-generated standing reference. With both feet on the floor, the G1 [supported its own weight](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-003.md#L3-L16), with the gantry ready to catch it.

The operator then switched to pose mode, where the reference comes from their tracked movements. [Within half a second](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L3-L23), both knees tucked up and the feet lifted off the floor. Fortunately, the gantry caught it. This was a scary surprise.

[![First G1 hardware test showing the unexpected leg tuck](sonic-first-hardware-test.jpg)](https://www.youtube.com/shorts/q-WN1YZ3Zr0)

*[First hardware session: the unexpected leg tuck](https://www.youtube.com/shorts/q-WN1YZ3Zr0).*

We had logged joint angles but [not the input pose](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L16-L26), so we could not establish the cause. NVIDIA’s [teleoperation guide](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/docs/source/user_guide/teleoperation.md#L75-L84) already warned about a stuck seated pose. We added [recording before and after pose conversion](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L181-L198).

After another PICO reconnect, an input-only diagnostic captured [853 identical bent-knee poses over about 15 seconds](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L209-L216), although the [operator stood upright](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/experiments/EXP-20261029-001/experiment.yaml#L134-L149). Timestamps advanced; the capture also had gaps over 100 milliseconds and failed validation. **Advancing timestamps don’t prove that tracking is live or correct.** Incorrect lower-body tracking remains our working explanation for the leg tuck, not a confirmed cause.

### 3. Second hardware session with voice feedback

We added spoken feedback and a startup gate, then rehearsed with robot commands disabled. During the dry run, the operator stood upright but heard a bent-knee warning, and the system refused to arm. After recalibration, [the reported knees were nearly straight and the full controller sequence completed](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L10-L29).

On hardware, the operator [completed the intended cycle](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L13-L19): planner mode, pose mode, back to planner mode, and stop. The session video also shows hopping during single-leg and step-up attempts; the single-leg stance was less steady than in simulation.

[![Second G1 hardware session with voice feedback](sonic-second-hardware-session.jpg)](https://www.youtube.com/watch?v=zMs1vGvTikg)

*[Hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg), including single-leg attempts at [1:17](https://www.youtube.com/watch?v=zMs1vGvTikg&t=77s) and [2:08](https://www.youtube.com/watch?v=zMs1vGvTikg&t=128s).*

## What we learned

### 1. Design the interface, engineering harness, and process together

A capable policy still needs controls, checks, and procedures that people can understand and rehearse.

**Interface.** Give an immersed operator feedback they can perceive. Our [G1 head speaker](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/data_collection/text_to_speech.py#L93-L111) announced tracking, arming, and startup; [mode announcements were dry-run-only](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2269-L2278). Button actions need deliberate activation and clear confirmation. Our [controls](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2106-L2231) were A+B to arm (permit startup), then release all buttons; A+B+X+Y to start or stop; A+X to switch planner/pose modes.

**Engineering harness.** Make input checks and recording part of the control workflow. Our [startup gate](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/teleop/xr_preflight.py#L99-L169) required timely, changing tracking data and an upright reported stance. It did not prove that the pose matched the operator. Use a shared clock so input, command, and robot-state records can be aligned.

**Process.** Rehearse the people as well as the software. Our [dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#in-lab-dry-run-before-physical-execution) let the headset operator practice the complete sequence, including the posture check and stop, without robot commands. Include both operators in rehearsals, and repeat them whenever the interface changes.

### 2. Calibrate the tracking setup, not just the robot

A learned controller follows the input it receives; check that input before blaming the policy. We [checked the G1’s starting posture and aligned the operator with it](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.yaml#L25-L42), consistent with [NVIDIA’s guidance](https://github.com/NVlabs/GR00T-WholeBodyControl/issues/107#issuecomment-4246746293). But physical alignment alone was insufficient: the reported skeleton also had to match the operator and respond to movement. Calibration covers the human-tracking side of the system too. For future rehearsals, we would prompt an elbow bend and return with robot commands disabled, then check the recorded pose against that motion.

### 3. Log enough to explain and replay what happened

Record enough to reconstruct the input, command, and physical response. Logging every stream at full rate costs storage and compute; omitting the pose input left us unable to explain the leg tuck. Our test for “enough” is whether the records could support explanation and replay. The [core streams and context](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L50) are:

- Raw tracking, button states, converted poses, and mode changes.
- Sent commands, measured joints, and base motion.
- Initial state, physical conditions, operator observations, and run-linked video.
- [Code, policy, and configuration versions](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/experiments/EXP-20261029-001/experiment.yaml#L16-L20).

[Packet replay](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/replay_zmq_packet_capture.py#L14-L58) and [MuJoCo tooling](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/run_sim_loop.py#L1-L68) exist, but [full replay remains unvalidated](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L218-L221).

## Open questions: compare notes with us

We would especially welcome help understanding the hardware hopping and [validating the response to tracking loss during motion](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L69-L73). Our startup checks don’t cover that case. Three further experiments might interest others:

**Does a learned dynamics model help balance transfer to hardware?** [SuperMimic](https://supermimic.github.io/) trains through a learned dynamics model. We’d compare it with SONIC on the same recorded leg lift in simulation, followed by matched hardware trials. Have you compared their balance or recovery behavior?

**Has anyone adapted SONIC to the 23-DoF G1?** We have one alongside our 29-DoF robot. [Adapting the model, joint mapping, and controller](https://nvlabs.github.io/GR00T-WholeBodyControl/user_guide/new_embodiments.html) may require retraining. We’d like to compare approaches, starting with simple standing and leg-lift tests in simulation.

**On a Meta Quest Pro, how far can three-point tracking go without foot trackers?** We’ve used [XRoboToolkit’s Quest app](https://github.com/XR-Robotics/XRoboToolkit-Unity-Client-Quest) to [move two simulated arms](https://github.com/davidwei/robotics-labbook/blob/aa8d2b6b28e4ccedd6cbaffa9982ea5426174225/sessions/2026-11-16-quest-pro-xrobotoolkit-mujoco/session.md). SONIC’s [head-and-wrists interface](https://arxiv.org/html/2511.07820v4#S2.SS4) is a starting point; a full-body leg lift raises a harder question about the missing lower-body information.

Thanks to the friend who lent us the PICO setup and to the second operator. If you’re reproducing SONIC, testing another headset, or investigating these questions, [email Moissan Club](mailto:info@moissan.org) with your robot, headset, checkpoint, and observations. Short clips and configuration details would help us compare results; we’d also welcome a visit.

## References and lab notes

- **SONIC:** [paper](https://arxiv.org/html/2511.07820v4), [deployment documentation](https://nvlabs.github.io/GR00T-WholeBodyControl/).
- **Reproduction:** [tested fork at 20105809](https://github.com/MoissanClub/GR00T-WholeBodyControl/tree/20105809c6339ea1215542615e146f975c94081c), [full public labbook](https://github.com/davidwei/robotics-labbook), [lab protocol](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md).
- **Experiment records:** [October 30](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md), [November 3 dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md), [November 3 hardware](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md).
- **Videos:** [simulation](https://www.youtube.com/watch?v=0tBmgZnV5GU), [first hardware session](https://www.youtube.com/shorts/q-WN1YZ3Zr0), [second hardware session](https://www.youtube.com/watch?v=zMs1vGvTikg).
