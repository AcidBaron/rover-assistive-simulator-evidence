# FINAL4 R8.3 — Human-priority passage during FOLLOW

**Engineering evidence update · 10 December 2026 · Marco Pantò**  
Documentation and evidence tables licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

This supplement extends the human-priority yielding and bidirectional FOLLOW evidence in the existing inventory. FINAL4 R8.3 was accepted by the project owner as a stable **simulation checkpoint**. The observations below come from operator sessions in a domestic Gazebo model using ROS 2 Jazzy and Nav2.

## The passage that blocked and the two repeats

The recorded random seed `10032066223121382089` generated the first three resident destinations in the same order: kitchen, living room, bedroom. Timing, sensor observations and encounter poses varied across runs. Times below start at the first resident plan for the living-room-to-bedroom leg.

| Session on 10 December, Europe/Rome | Outcome during FOLLOW | Resident wait episodes on that leg | Elapsed time |
| --- | --- | ---: | ---: |
| R8.2 · 13:31:12 | A second clearance detour placed the rover in the living-room exit. The resident stayed blocked until operator STOP. | 1 | 153.22 s to FOLLOW STOP, without arrival |
| R8.3 · 14:06:46 | Resident reached the bedroom with FOLLOW active. | 0 | 82.77 s to arrival |
| R8.3 · 14:28:54 | Resident reached the bedroom with FOLLOW active after two `NO_PATH` waits and two resume requests. A hold after a stalled clearance detour timed out and recovery subsequently continued. | 2 | 178.80 s to arrival |

Both R8.3 repeats completed the transfer. The times describe separate operator runs and are unsuitable for estimating a speedup or a population success rate.

## Direct observation of the new handoff

In the 14:43:28 session, the resident was going from the entrance to the study. A clearance detour ended and the controller confirmed that the previous action had released ownership. The resident was already executing a computed detour. The rover remained stationary for **31.89 s** while the resident passed. The resident passage event preceded the handoff release by about **6 ms**. The same FOLLOW mission dispatched a source-exit action after release, and the resident reached the study. This session recorded **zero `WAIT_ROVER` episodes**.

| Event | Seconds from first operator command |
| --- | ---: |
| Resident's dynamic path found | 224.727 |
| Stationary handoff after clearance-detour release | 224.982 |
| Resident passage confirmed | 256.868 |
| Handoff released | 256.874 |
| FOLLOW source-exit action dispatched | 256.878 |
| Resident arrived in the study | 289.831 |

This episode exercises the `after_detour_release` branch with a completed passage. The second seeded session also exercised that branch and recorded an expiry. The resident state and planner outcome are available inside this simulator. A physical implementation needs its own observable passage and release signals.

## Coordinated recovery after a failed path

In the 14:06:46 session, a separate local PASSAGE encounter started from a failed resident plan. The simulated move-aside request triggered a guarded Nav2 deviation. The rover moved **0.801 m**. The deviation reached a successful action terminal, the coordinator issued **one** resume request, and the resident found a complete path and passed. The operator later stopped the resident's wider route. This episode exercises the R8.2 coordination change carried into R8.3. The request here comes from the simulated resident; a physical voice interface requires separate validation.

## Other integration observations

- Four FOLLOW runs recorded a clean mission terminal after operator STOP. The observed interval from menu dispatch to the mission terminal was **0.46–0.61 s**. This measures the simulator software lifecycle.
- Five rover navigation jobs returned code 0 with confirmed motion release. They included room navigation, return to base and a house tour.
- Seven assist/search attempts logged a found-and-stopped terminal and two ended by operator STOP. The completed set comprised **three simulated FALL**, **two SOS**, **one HELP** and **one SEARCH**. One FALL required a simulator posture retry before the assist mission began. Measured assist/search stops ranged from **1.17 to 2.50 m**, rounded to two decimals. The tests exercise the operator and navigation integration using a simulated person.

## Evidence and scope

The three R8.3 bundles passed ZIP CRC, file size and SHA-256 manifest checks. Their embedded artifact identity, handoff and source provenance matched the delivered checkpoint. The package also passed **727 offline regression tests**. Each archive uses the launcher status `candidate_clean`; in-session outcomes above come from mission, planner and motion-terminal events. The sample supports the observed transitions and recovery cases. Hardware braking, real-person perception, real-world safety, false-alarm rates and performance across floorplans require physical measurements.

| Original RESULTS archive | Bytes | SHA-256 |
| --- | ---: | --- |
| `FINAL4_0_R8_2_operator_session_20261210_133112_48103_RESULTS_candidate_clean.zip` | 371890 | `de2da20628df3ddef4471f0fe1a706d0f6dcb73414b6dcaa6b47bf9d58e4408e` |
| `FINAL4_0_R8_3_operator_session_20261210_140646_54651_RESULTS_candidate_clean.zip` | 6175440 | `9a492ea579b8c055a78c4837230bf008a2b5ddf09360b3813e3a1dc1e389c329` |
| `FINAL4_0_R8_3_operator_session_20261210_142854_69225_RESULTS_candidate_clean.zip` | 544112 | `d972d7172086aa31c7ac2d20ab006774f3cedc85594ee756c402affedfb20e7f` |
| `FINAL4_0_R8_3_operator_session_20261210_144328_77845_RESULTS_candidate_clean.zip` | 5316063 | `8be9ce3f6cf15499199f1bd190c28eadf062d5b68fabd72ed125482df9380726` |

The original archives are retained by the project. Timings are derived from the operator history, resident planner events and FOLLOW controller traces. The immutable R8.3 simulator package SHA-256 is `313fa6791c9925f575c9c942f817130ccfec07d97c6b01c6bb2fcbedee3f1faa`.
