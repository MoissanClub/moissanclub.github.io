---
title: "Experimenting with full-body VR teleoperation using SONIC"
date: 2026-12-01T09:00:00-08:00
slug: "sonic-vr-teleoperation"
description: "Calibration, control design, and logging lessons from PICO 4 teleoperation in simulation and on a 29-DoF Unitree G1."
author: "Moissan Club"
draft: true
---

The idea of VR teleoperation is easy to picture: you move, the headset system estimates your pose, and the robot follows. [SONIC](https://arxiv.org/html/2511.07820v4#S2.SS4) is NVIDIA’s learned controller for whole-body humanoid movement. After seeing [NVIDIA’s demos](https://nvlabs.github.io/GR00T-WholeBodyControl/tutorials/vr_wholebody_teleop.html#sonic-low-latency), we wanted to try it in the MuJoCo simulator and on the 29-DoF Unitree G1 in our lab. This was our first attempt to run a third-party whole-body control policy on the G1.

Three lessons stood out: calibrate both the robot and the tracking setup; design the operator interface, engineering safeguards, and operating process with as much care as the policy; and log enough data to explain what happened. One observation made the engineering lesson especially clear: PICO could keep advancing its timestamps while reporting the wrong body posture.

We’ve linked the experiment records and run logs in our [public labbook](https://github.com/davidwei/robotics-labbook) so others can inspect what happened.

## Preparing the hardware

Reproducing NVIDIA’s setup meant finding the headset, using a compatible G1 configuration, and updating the onboard software.

The original consumer PICO 4 is not listed in PICO’s [U.S. storefront](https://business.picoxr.com/us/pricing); its [consumer launch](https://www.qualcomm.com/news/onq/2022/10/snapdragon-xr2-powers-all-in-one-vr-headset-in-new-pico-4) covered markets in Europe and Asia. We used a [borrowed PICO 4 with two foot trackers](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/projects/pico-4-loan/README.md#L3-L6).

On the robot side, we used our [29-DoF Unitree G1](https://www.unitree.com/g1/). NVIDIA’s released [SONIC checkpoints](https://huggingface.co/nvidia/GEAR-SONIC#model-checkpoints) output 29 joint commands. The 23-DoF model has [six fewer waist and wrist joints](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/gear_sonic_deploy/src/g1/g1_deploy_onnx_ref/include/robot_parameters.hpp#L90-L125) and would need an adaptation.

Our G1 arrived in early 2026 with JetPack 5. [NVIDIA’s deployment guide](https://nvlabs.github.io/GR00T-WholeBodyControl/getting_started/installation_deploy.html#prerequisites) requires JetPack 6 and TensorRT 10.7 for the G1’s onboard Orin. We followed [NVIDIA’s G1 flashing guide](https://nvlabs.github.io/GR00T-WholeBodyControl/references/jetpack6.html) to install JetPack 6.2 on its NVMe SSD and update the Orin NX module’s firmware. This meant opening the robot to access the onboard computer’s internal USB port and SSD.

![G1 with its back cover removed for the JetPack and firmware upgrade](g1-jetpack-upgrade.jpg)

*The G1 during the JetPack upgrade.*

## Experiments with SONIC

### 1. Simulation in MuJoCo

The simulated G1 followed the operator onto one leg and held its balance long enough to reach down and touch its ankle. [XRoboToolkit](https://xr-robotics.github.io/) streamed the operator’s PICO pose estimates to SONIC, which controlled the virtual G1 in [MuJoCo](https://mujoco.org/).

[![Simulated Unitree G1 holding a single-leg stance at 1:00](sonic-simulation-single-leg-1m00s.png)](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s)

*[Simulation ankle touch at 1:00](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s). The virtual G1 is on the monitor at left; the operator is on the right.*

### 2. First hardware test on the G1

Before trying full-body teleoperation, we checked that the G1 could stand in planner mode, where SONIC generates the motion for the robot to follow. With both feet on the floor and an overhead gantry ready to catch it, the robot [stood under its own weight](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-003.md#L3-L16) as expected.

In the teleoperation test, we switched to pose mode, where SONIC follows the operator’s tracked body movements. We planned to try a slow bend of both elbows. [Within half a second of the switch](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L3-L23), both knees tucked up and the robot’s feet lifted off the floor. The gantry caught it. This was a scary surprise.

[![First G1 hardware test showing the unexpected leg tuck](sonic-first-hardware-test.jpg)](https://www.youtube.com/shorts/q-WN1YZ3Zr0)

*[First hardware test: the unexpected leg tuck](https://www.youtube.com/shorts/q-WN1YZ3Zr0).*

We had recorded the G1’s joint angles during the leg tuck, but [hadn’t saved the pose PICO sent](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L16-L26) at that moment. Without that input, we could not determine what caused the unexpected movement.

NVIDIA’s [teleoperation guide](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/docs/source/user_guide/teleoperation.md#L75-L84) warns that PICO can get stuck reporting a seated pose. Other reports discuss matching the starting posture ([issue #107](https://github.com/NVlabs/GR00T-WholeBodyControl/issues/107#issuecomment-4246746293)) and a G1 folding when foot trackers were missing ([pull request #288](https://github.com/NVlabs/GR00T-WholeBodyControl/pull/288)).

After the experiment, we added [recording at both ends of the pose conversion](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L181-L198): PICO’s raw tracked skeleton and the converted pose packets sent to SONIC. This would let us inspect the tracking output and the controller’s input separately.

In a later input-only tracking diagnostic, with no robot commands being sent, the [operator stood upright](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/experiments/EXP-20261029-001/experiment.yaml#L134-L149). PICO nevertheless reported a frozen pose with deeply bent knees: [853 identical body-pose samples over about 15 seconds](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L209-L216). The timestamps kept advancing, but the reported posture was wrong. **Signal freshness and correct tracking are separate checks.**

Incorrect lower-body tracking became our working explanation for the leg tuck. Without the original input recording, we could not rule out [a conversion error or the policy’s response to the mode transition](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L16-L21). The later diagnostic showed a plausible failure mechanism; it did not establish the cause of the original incident.

### 3. Completing a run with voice feedback

The first test also exposed a practical problem for the operator: reading a terminal interrupted the VR workflow, and [removing the headset meant recalibrating the foot trackers](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67) before continuing. In our local lab setup, spoken prompts came from the [G1’s head speaker](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/data_collection/text_to_speech.py#L93-L111). It announced the posture PICO was reporting and which button to press next, so the operator could hear the feedback while keeping the headset on.

We then rehearsed the operating sequence in a [dry run with robot commands disabled](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L3-L29). The operator was standing upright and heard the G1 report bent knees. The system held off on arming, the step that grants permission to start robot control once tracking passes the check. Starting motion is a separate step.

After recalibration, a [five-second window of tracking data](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L16-L29) showed nearly straight knees and pose estimates that were updating. The operator could then rehearse arming and starting from the headset. If tracking dropped before startup, we needed to recalibrate the trackers and pass a [fresh tracking check](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2134-L2188) before arming again.

That safeguard covered startup. We had not yet validated the response to [tracking loss while the robot was already moving](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L69-L73), which remained an important limit on what we had demonstrated.

For the physical test, we kept the gantry in place and had a [second operator available to stop the run locally](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L3-L6). We started the recorder, waited for SONIC to finish loading, and enabled the PICO controls. The headset operator [completed one run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L8-L24): planner mode, pose mode, back to planner mode, then stop.

Standing on one leg and stepping onto a box were harder. In these [single-leg and step-up attempts](https://www.youtube.com/watch?v=zMs1vGvTikg), the G1 kept hopping. We did not see the steady single-leg stance we had seen in MuJoCo.

[![Second G1 hardware session with voice feedback](sonic-second-hardware-session.jpg)](https://www.youtube.com/watch?v=zMs1vGvTikg)

*[Hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg), including the [single-leg attempt at 1:17](https://www.youtube.com/watch?v=zMs1vGvTikg&t=77s) and [single-leg attempt at 2:08](https://www.youtube.com/watch?v=zMs1vGvTikg&t=128s).*

On a second attempt at the same operating sequence, we expected one switch into pose mode and one return. Instead, the log showed [six of each](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L26-L35). A+X means pressing the A and X buttons together on the handheld controllers; it toggles between the two modes. The code can register another switch if one button is [released and pressed again](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2106-L2231) while the other remains held. We have not confirmed whether that caused the extra changes. The run was stopped locally, and the unexpected transitions gave us a concrete reason to revisit the operator interface.

The repeat also exposed a logging gap: the robot-state recorder [finished before the control session had fully ended](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L37-L43). We were missing part of the evidence around shutdown, just when we needed to understand how the run ended.

## What we learned

### 1. Calibrate both the robot and the tracking setup

Before enabling control, check the robot’s starting pose and whether the tracked skeleton matches the operator. An upright person reported as crouching is a problem even when the timestamps look current. Our procedure now includes [checking the tracked posture and recalibrating the foot trackers whenever the headset comes off](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67).

### 2. Design the interface, safeguards, and operating process together

Voice feedback helped the operator stay in the headset. The startup check kept unreliable tracking from enabling control. The dry run let us rehearse the sequence and catch a posture mismatch before the robot moved. These parts of the control system deserve as much attention as the policy itself.

The button behavior also showed why each deliberate action should produce one intended mode change, with feedback confirming the result. Our [operating procedure](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#in-lab-dry-run-before-physical-execution) includes the second operator’s role, so the rehearsal covers the people as well as the software.

### 3. Log enough data to explain what happened

The leg tuck and the extra mode changes showed what we lose when we cannot connect a robot’s movement to its input. We need a [shared timeline](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L50) of planned actions, raw headset poses and button states, mode changes, commands sent to SONIC and the robot, and measured robot motion. Operator observations and synchronized video add context. Recording needs to continue through [shutdown and settling](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L52).

The difference between the simulated ankle touch and the hardware single-leg attempts also needs better evidence. The gantry may have altered the loading during the balance attempts, but we did not measure its tension or synchronize the video with joint data. We could document the difference without explaining its cause. A better comparison would repeat the same single-leg and step-up tasks with documented physical conditions and aligned recordings.

## Next steps

We’d first test three improvements to the control workflow:

- Validate the response to tracking loss during active control, under gantry protection.
- Test a complete-release requirement for A+X, with an audible confirmation of the accepted mode.
- Align the input, mode, command, and robot-state logs, and verify that recording continues through shutdown and settling.

We’d also like to explore three further experiments:

**Compare SONIC with [SuperMimic](https://supermimic.github.io/).** SuperMimic [learns a dynamics model](https://arxiv.org/abs/2610.28480) to train its whole-body tracker. We’d give both controllers the same recorded leg lift in simulation and compare tracking accuracy and hold time. This would compare the controllers under matched simulated conditions. A later matched hardware trial would be needed to test how well either result transfers.

**Try SONIC on the 23-DoF G1.** We’d investigate the [changes needed](https://nvlabs.github.io/GR00T-WholeBodyControl/user_guide/new_embodiments.html) to the robot model, joint mapping, and control configuration, and whether the policy would need retraining. We’d begin in simulation with standing, bending both elbows, and lifting one leg.

**Try a Meta Quest Pro with XRoboToolkit.** We’ve used [XRoboToolkit’s Quest app](https://github.com/XR-Robotics/XRoboToolkit-Unity-Client-Quest) to [move two simulated arms](https://github.com/davidwei/robotics-labbook/blob/aa8d2b6b28e4ccedd6cbaffa9982ea5426174225/sessions/2026-11-16-quest-pro-xrobotoolkit-mujoco/session.md). We’d try SONIC’s [three-point interface](https://arxiv.org/html/2511.07820v4#S2.SS4), using the head and both wrists, before investigating the tracking needed for the full-body leg-lift task.

Thanks to the friend who lent us the PICO setup and to the second operator who helped with the physical tests.

If you’ve tried SONIC with another G1 configuration or VR headset, we’d like to compare notes at Moissan Club.

## References and lab notes

The links throughout the article point to the specific findings and code discussed. These are the main resources for exploring further:

- **SONIC:** [paper](https://arxiv.org/html/2511.07820v4), [code and documentation](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/README.md).
- **Our implementation:** [Moissan Club’s tested SONIC fork](https://github.com/MoissanClub/GR00T-WholeBodyControl/tree/20105809c6339ea1215542615e146f975c94081c).
- **Experiment records:** [October 30 hardware tests and tracking diagnostics](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md), [November 3 dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md), [November 3 physical tests](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md).
- **Lab procedure:** [rehearsal, physical execution, and recording](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md).
- **Videos:** [simulation ankle touch at 1:00](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s), [first hardware test](https://www.youtube.com/shorts/q-WN1YZ3Zr0), [hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg).
