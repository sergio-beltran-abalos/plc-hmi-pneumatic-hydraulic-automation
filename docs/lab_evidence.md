# PLC laboratory evidence

Original screenshots and bench photographs from the UTEC Hydraulic and Pneumatic Systems laboratory reports, 2025. The images show the team's implemented TIA Portal Ladder networks and physical wiring. Individual figures are preserved from the reports, with the PDF viewer page numbers provided for provenance.

## Lab 4 — Electropneumatic timed cascade

Exercise 2 applies a cascade sequence with timed delays and repeated cycles using Siemens S7-1200 digital I/O. The documented examples include memory-bit transitions, timer and counter logic, simulation waveform and a physical Festo implementation.

| Implementation evidence | Source PDF page |
| --- | ---: |
| [Start and first cascade networks](../assets/lab_evidence/pneumatic_cascade_networks_1_2.png) | 15 |
| [Cascade latch and first timing logic](../assets/pneumatic_cascade_ladder.png) | 15 |
| [Intermediate memory logic and TON 2 s](../assets/lab_evidence/pneumatic_cascade_memory_timer.png) | 16 |
| [Output and cycle-counting networks](../assets/ladder_ctu_counter_cascade.png) | 17 |
| [Additional transition network](../assets/lab_evidence/pneumatic_cascade_network_9.png) | 17 |
| [Physical timed-cascade bench](../assets/lab_evidence/pneumatic_timed_cascade_bench.jpg) | 18 |

![Start and initial transition networks](../assets/lab_evidence/pneumatic_cascade_networks_1_2.png)

![Cascade memory and timer](../assets/lab_evidence/pneumatic_cascade_memory_timer.png)

![Timed cascade bench](../assets/lab_evidence/pneumatic_timed_cascade_bench.jpg)

## Lab 7 — Electrohydraulic SET/RESET sequence

The eight captured Ladder networks show the progression of memory states s1–s7, alternating solenoid outputs, sensor-triggered transitions and timed dwell. The report documents its physical implementation on a Festo electrohydraulic bench.

| Network | Evidence | Source PDF page |
| ---: | --- | ---: |
| 1 | [Start transition](../assets/lab_evidence/hydraulic_sr_network_1.png) | 11 |
| 2 | [Solenoid and state latching](../assets/lab_evidence/hydraulic_sr_network_2.png) | 11 |
| 3 | [Sensor-driven transition](../assets/lab_evidence/hydraulic_sr_network_3.png) | 12 |
| 4 | [TON timing and next state](../assets/ladder_step_sequencer_ton.png) | 12 |
| 5 | [Direction transition](../assets/lab_evidence/hydraulic_sr_network_5.png) | 13 |
| 6 | [Output and state reset](../assets/lab_evidence/hydraulic_sr_network_6.png) | 13 |
| 7 | [Second TON and state transition](../assets/ladder_step_sequencer_timer2.png) | 14 |
| 8 | [End-state reset](../assets/lab_evidence/hydraulic_sr_network_8.png) | 14 |
| Bench | [Physical hydraulic implementation](../assets/lab_evidence/hydraulic_sr_bench.jpg) | 15 |

![First SET/RESET transition](../assets/lab_evidence/hydraulic_sr_network_2.png)

![Hydraulic TON network](../assets/ladder_step_sequencer_ton.png)

![Physical hydraulic bench](../assets/lab_evidence/hydraulic_sr_bench.jpg)

## Lab 7 — Analog instrumentation and operator interface

| Evidence | Source PDF page |
| --- | ---: |
| [NORM_X / SCALE_X Ladder networks](../assets/analog_scaling_ladder.png) | 22 |
| [SIMATIC KTP700 main screen](../assets/hmi_main_screen.png) | 24 |
| [Process screen with pressure and motor-speed indications](../assets/hmi_process_screen.png) | 25 |

The screenshots document the implemented logic and operator displays. Reproduction in TIA Portal requires the original editable project, PLC tag tables and hardware configuration. The [main README](../README.md) presents the project context, tools and contributors.
