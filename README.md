# Spike-DRL

Spiking Neural Networks for adaptive ECN tuning in datacenter networks.

This repository contains the public project artifacts for **Spike-DRL**, a B.Comp. dissertation project by **Yow Siao Kang** at the National University of Singapore, advised by **Dr. Chan Mun Choon**.

The project studies whether Spiking Neural Networks (SNNs) can act as hardware-friendly Deep Reinforcement Learning (DRL) policy networks for adaptive Explicit Congestion Notification (ECN) threshold control in datacenter switches.

## Motivation

Datacenter congestion can happen at microsecond timescales. A short microburst can fill shallow switch buffers quickly, and one delayed congestion signal can turn into millisecond-scale flow completion time penalties.

ECN is attractive because switches can mark packets before dropping them, and DCTCP-capable endpoints can react without changing the tenant application stack. The hard part is choosing the marking threshold:

- A low ECN threshold can throttle long elephant flows too early.
- A high ECN threshold can let short mice flows suffer tail-latency spikes.
- A static threshold cannot adapt well across changing workloads.

Prior DRL approaches such as ACC showed that learned ECN thresholds can outperform static settings, but conventional DNN inference is dense, floating-point-heavy, and typically runs in the control plane. Spike-DRL explores SNNs as a better match for data-plane timing and arithmetic.

## Project Question

Can an SNN-based DRL agent provide adaptive ECN threshold control that is both:

- higher-performing for latency-sensitive datacenter traffic, and
- more suitable for switch data-plane deployment than a DNN policy network?

## System Overview

Spike-DRL uses an ns-3 simulation environment connected to a Python DRL learner through ns3-gym and ZeroMQ.

At each decision step:

1. ns-3 exports per-queue telemetry from the RED queue discipline.
2. The Python learner observes queue state and chooses one of 10 ECN threshold templates.
3. ns-3 applies the selected ECN threshold until the next decision step.

All learner variants share the same Double DQN training loop. The comparison isolates the Q-network architecture:

- DNN: baseline multilayer perceptron policy.
- SNN: LIF spiking network with temporal membrane dynamics.
- Hybrid SNN+DNN: gated fusion of temporal SNN features and DNN features.
- DNN-DC and SNN-DC: decentralized per-agent variants for persistent local state.
- DNN-Large: matched-capacity control for the hybrid architecture.

## Evaluation Setup

The experiments evaluate:

- topologies: dumbbell and leaf-spine;
- traffic: DCTCP with mice and elephant flows plus bursty conditions;
- decision intervals: from `10xRTT` down to `0.01xRTT`;
- history windows: `k = 1` to `k = 50`;
- metrics: mice flow completion time, tail latency, packet loss, reward, and operation counts.

The `0.01xRTT` setting corresponds to roughly one decision per packet in the leaf-spine setup, making it the project's data-plane-speed regime.

## Key Findings

- Dynamic RL-based ECN tuning reduced mice mean flow completion time by roughly 9% to 15% compared with static ECN thresholds, while keeping packet loss near zero.
- At the same control-plane speed, SNN policies matched DNN policies while showing stronger tail-latency behavior in several settings.
- As decision intervals became faster, SNNs improved while DNNs tended to plateau or degrade.
- On the leaf-spine topology, decentralized persistent-membrane SNN control at `0.01xRTT` reduced mice mean FCT by 11.1% and P95 latency by 24.4% relative to the best centralized DNN at `10xRTT`.
- The same SNN-DC point also beat the strongest DNN-DC sweep point by 3.0% on mice FCT and 12.1% on P95 latency.
- At `k = 3`, the SNN hidden and output layers required about 6.2x fewer synaptic operations than the DNN's dense layers.
- A hybrid SNN+DNN model achieved the best centralized mice tail-latency results at `k = 3`, and an equal-compute DNN-Large control suggests the gain is architectural rather than just due to model size.

## Interpretation

The central idea is that SNN membrane state gives the controller a natural temporal memory. This is especially useful when each switch has its own local policy and persistent membrane state, because the model can carry local congestion context across packet-level decisions.

The project argues that SNNs are not merely cheaper replacements for DNNs. Their temporal inductive bias can make them better suited to microburst-scale congestion control.

## Limitations

The results should be read as a simulation-based feasibility study, not a production deployment claim.

- Experiments run in ns-3, not real switch hardware.
- Efficiency is measured by theoretical SOP/FLOP counts, not wall-clock energy or latency on a chip.
- The transport protocol is DCTCP only.
- The evaluated topologies and link rates are smaller than production datacenters.
- The 10-template ECN action space follows prior ACC-style design and was not independently swept.

## Artifacts

- [Full report](SpikeDRL_Report.pdf)
- [Presentation slides](SpikeDRL_Presentation.pdf)

## Tools Mentioned

- ns-3
- ns3-gym
- ZeroMQ
- Python
- PyTorch
- snnTorch

## Citation

If you reference this project, cite the dissertation report included in this repository:

```text
Yow, S. K. (2026). Spike-DRL for Adaptive ECN Tuning in Datacenter Networks.
B.Comp. Dissertation, National University of Singapore.
```
