---
title: "Experimenting with full-body VR teleoperation using SONIC"
date: 2026-12-01T09:00:00-08:00
slug: "sonic-vr-teleoperation"
description: "Calibration, operator workflows, and logging lessons from VR teleoperation in simulation and on a 29-DoF Unitree G1."
author: "Moissan Club"
draft: true
---

The idea of VR teleoperation is easy to picture: you move, the headset system estimates your pose, and the robot follows. [SONIC](https://arxiv.org/html/2511.07820v4) is NVIDIA’s learned controller for whole-body humanoid movement. After seeing [NVIDIA’s demos](https://nvlabs.github.io/GR00T-WholeBodyControl/tutorials/vr_wholebody_teleop.html#sonic-low-latency), we wanted to try it in the simulation and on the Unitree G1 in our lab. This was our first attempt to run a third-party whole-body control policy on the G1.

Three lessons stood out: calibrate both the robot and the tracking setup; design the operator interface, engineering harness, and operating process with as much care as the policy; and log enough data to explain what happened and support repeatable experiments.

We’ve linked the experiment records and run logs in the [labbook](https://github.com/davidwei/robotics-labbook) so others can inspect what happened.

## Preparing the hardware

Reproducing NVIDIA’s setup meant finding the headset, using a compatible G1 configuration, and updating the onboard software.

The consumer PICO 4 is not listed in PICO’s [U.S. storefront](https://business.picoxr.com/us/pricing); its [consumer launch](https://www.qualcomm.com/news/onq/2022/10/snapdragon-xr2-powers-all-in-one-vr-headset-in-new-pico-4) covered markets in Europe and Asia. We used a borrowed PICO 4-family headset with two foot trackers, which is likely a standard PICO 4 but we [cannot definitively confirm the model](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/projects/pico-4-loan/README.md#L3-L11).

On the robot side, we used our [29-DoF Unitree G1](https://www.unitree.com/g1/). NVIDIA’s released [SONIC checkpoints](https://huggingface.co/nvidia/GEAR-SONIC#model-checkpoints) output 29 joint commands. We also have a 23-DoF Unitree G1 in the lab; but the 23-DoF model has [six fewer waist and wrist joints](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/gear_sonic_deploy/src/g1/g1_deploy_onnx_ref/include/robot_parameters.hpp#L90-L125) and would need an adaptation.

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

In the teleoperation test, the operator pressed A and X together on the handheld controllers (A+X) to switch to pose mode, where SONIC follows the operator’s tracked body movements. We planned to try a slow bend of both elbows. [Within half a second of the switch](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L3-L23), both knees tucked up and the robot’s feet lifted off the floor. The gantry caught it. This was a scary surprise.

[![First G1 hardware test showing the unexpected leg tuck](sonic-first-hardware-test.jpg)](https://www.youtube.com/shorts/q-WN1YZ3Zr0)

*[First hardware test: the unexpected leg tuck](https://www.youtube.com/shorts/q-WN1YZ3Zr0).*

We had recorded the G1’s joint angles during the leg tuck, but [hadn’t saved the pose PICO sent](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/runs/RUN-20261030-004.md#L16-L26) at that moment. Without that input, we could not definitively determine what caused the unexpected movement. NVIDIA’s [teleoperation guide](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1fa5f7fa3966cbd4845c4e641d13c3f0cd5b0d9b/docs/source/user_guide/teleoperation.md#L75-L84) warns that PICO can get stuck reporting a seated pose. Other reports discuss matching the starting posture ([issue #107](https://github.com/NVlabs/GR00T-WholeBodyControl/issues/107#issuecomment-4246746293)) and a G1 folding when foot trackers were missing ([pull request #288](https://github.com/NVlabs/GR00T-WholeBodyControl/pull/288)). These reports pointed us toward the tracking input.

After the experiment, we added [recording at both ends of the pose conversion](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L181-L198): PICO’s raw tracked skeleton and the converted pose packets sent to SONIC. This would let us inspect the tracking output and the controller’s input separately.

In a later input-only tracking diagnostic, with no robot commands being sent, the [operator stood upright](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/experiments/EXP-20261029-001/experiment.yaml#L134-L149). PICO nevertheless reported a frozen pose with deeply bent knees: [853 identical body-pose samples over about 15 seconds](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L209-L216). The timestamps kept advancing, but the pose was frozen and wrong. The capture also had six timestamp gaps longer than 100 milliseconds, and the input validator rejected it. This is a key lesson: **Advancing timestamps don’t prove the tracking is live or the controller is calibrated; we need to check that the pose responds to the operator’s movement and matches their posture before operation.**

Incorrect lower-body tracking became our working explanation for the leg tuck.

### 3. Second hardware session with voice feedback

Before returning to hardware, we used what we learned in simulation and the first test to improve three parts of the control setup:

- **Interface.** We used the [G1’s head speaker](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/data_collection/text_to_speech.py#L93-L111) for spoken tracking and startup feedback, plus [step-by-step button prompts during the dry run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L3-L14). The operator could hear the system’s status while keeping the headset on.
- **Engineering harness.** We added [raw and converted pose logging](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-10-30-g1-sonic-pc2-suspended/session.md#L187-L207) and a [startup gate](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/utils/teleop/xr_preflight.py#L99-L169) for timely, changing pose data and an upright stance. Arming gives permission to start robot control; the gate [blocks arming and gives spoken warnings when tracking fails before startup](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2134-L2194). It does not verify that pose changes match the operator’s movement, and [tracking-loss handling during motion remains unvalidated](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L69-L73).
- **Process.** We rehearsed the full controller sequence in a [dry run with robot commands disabled](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L10-L14) and [recalibrated the foot trackers whenever the headset came off](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67). For physical tests, we cleared the movement area and retained the [gantry, second operator, local keyboard stop, and facility E-stop](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/runs/RUN-20261103-002.yaml#L16-L21).

#### Dry run

The operator was standing upright but heard the G1 report bent knees, and the system refused to arm. After recalibration, a [five-second window of tracking data](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L16-L29) showed nearly straight knees and pose estimates that were updating. The operator then [completed the controller sequence](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-dryrun/session.md#L10-L14): arm, start, enter pose mode, return to planner mode, and stop.

#### First run

We started the recorder, waited for SONIC to finish loading, and enabled the PICO controls. The headset operator [completed one run](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L8-L24): planner mode, pose mode, back to planner mode, then stop.

#### Second run

Before the second attempt, [intermittent tracking canceled the first accepted arm](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L26-L28). We passed a fresh tracking check, armed again, and started.

We expected one switch into pose mode and one return. Instead, the log showed [six of each](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L29-L35). We stopped SONIC locally when the repeated toggles went beyond the planned sequence.

The repeat also exposed a logging gap: the [fixed 600-second robot-state recording window expired about 97 seconds before the headset software’s final “off” message](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L37-L43), leaving the end of the run, including the stop, uncovered by that recording. SONIC’s own logs and the PICO packet logs continued.

After stopping SONIC, we [restored Unitree’s stock controller separately](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L45-L60), keeping the gantry in place.

#### Balance attempts

Separately, the [hardware video](https://www.youtube.com/watch?v=zMs1vGvTikg) shows the G1 repeatedly hopping during single-leg and step-up attempts. We did not see the steady single-leg stance we had seen in MuJoCo. These observations rely on the video: we did not document the attempts separately in the [run notes](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L13-L35) or link the footage to a numbered run.

[![Second G1 hardware session with voice feedback](sonic-second-hardware-session.jpg)](https://www.youtube.com/watch?v=zMs1vGvTikg)

*[Hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg), including single-leg attempts at [1:17](https://www.youtube.com/watch?v=zMs1vGvTikg&t=77s) and [2:08](https://www.youtube.com/watch?v=zMs1vGvTikg&t=128s).*

## What we learned

### 1. Calibrate both the robot and the tracking setup

Before enabling control, check the robot’s starting pose and whether the tracked skeleton matches the operator. An upright person reported as crouching is a problem even when the timestamps look current. Our procedure now includes [checking the tracked posture and recalibrating the foot trackers whenever the headset comes off](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L62-L67).

### 2. Design the interface, engineering harness, and process together

We learned to give these parts of robot control as much attention as the policy itself.

- **Interface.** Voice feedback helped the operator stay in the headset while hearing tracking status and startup instructions. Button design needs equal care. The [A+X mode-switch code](https://github.com/MoissanClub/GR00T-WholeBodyControl/blob/20105809c6339ea1215542615e146f975c94081c/gear_sonic/scripts/pico_manager_thread_server.py#L2106-L2231) can register another switch if one button is released and pressed again while the other remains held; we have not confirmed whether this caused the repeat’s extra changes. In Unitree’s controller-based motion mode, a [single press of A exits teleoperation](https://github.com/unitreerobotics/xr_teleoperate/blob/7e5026e4732cf166bcd1210d7958a75575d5fc95/teleop/teleop_hand_and_arm.py#L354-L362). In our tests, accidental presses caught operators by surprise. Each deliberate action should produce one intended transition, with clear feedback confirming the result.
- **Engineering harness.** The [startup check](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L26-L28) blocked unreliable tracking before control was enabled. Checking packet timing and pose variation helps expose delayed or frozen input; advancing timestamps alone are not enough. These checks do not establish why tracking failed or verify that the pose matches the operator’s movement. [Tracking-loss handling during motion remains unvalidated](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/sessions/2026-11-03-g1-sonic-pico-voice-physical/session.md#L69-L73).
- **Process.** A [dry run with robot commands disabled](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#in-lab-dry-run-before-physical-execution) helped the operator learn the control sequence as we continued to revise the interface. It also caught a posture mismatch before the robot moved. Rehearsal should cover both operators and the stop sequence, especially after interface changes.

### 3. Log enough data to explain what happened

The leg tuck and the extra mode changes showed what we lose when we cannot connect a robot’s movement to its input. We need a [shared timeline](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L50) of planned actions, raw headset poses and button states, mode changes, commands sent to SONIC and the robot, and measured robot motion. Operator observations and synchronized video add context. Recording needs to continue through [shutdown and settling](https://github.com/davidwei/robotics-labbook/blob/3f9c252770fc48cd52a33470e37406ae10f114a9/docs/lab-protocol.md#L49-L52).

The difference between the simulated ankle touch and the hardware single-leg attempts also needs better evidence. The gantry may have altered the loading during the balance attempts, but we did not measure its tension or synchronize the video with joint data. The video showed the difference, but our records did not establish its cause. A better comparison would repeat the same single-leg and step-up tasks with documented physical conditions and aligned recordings.

## Next steps

We’d first test four improvements to the control workflow:

- Validate the response to tracking loss during active control, under gantry protection.
- Have the second operator verify that the tracked skeleton follows a prompted elbow bend and return, with robot commands disabled.
- Test a complete-release requirement for A+X, with an audible confirmation of the accepted mode.
- Align the input, mode, command, and robot-state logs, and verify that recording continues through shutdown and settling.

We’d also like to explore three further experiments:

**Compare SONIC with [SuperMimic](https://supermimic.github.io/).** SuperMimic [learns a dynamics model](https://arxiv.org/abs/2610.28480) to train its whole-body tracker. We’d give both controllers the same recorded leg lift in simulation and compare tracking accuracy and hold time. This would compare the controllers under matched simulated conditions. A later matched hardware trial would be needed to test how well either result transfers.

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
- **Videos:** [simulation ankle touch at 1:00](https://www.youtube.com/watch?v=0tBmgZnV5GU&t=60s), [first hardware test](https://www.youtube.com/shorts/q-WN1YZ3Zr0), [hardware session with voice feedback](https://www.youtube.com/watch?v=zMs1vGvTikg).
