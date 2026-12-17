---
layout: dissemination
title: "Machine learning for flight control: testing a learned controller against a classical one in real flight"
date: 2026-12-17
wg: 2
short-description: "TUBITAK-awarded project on RL-based control of UAVs."
image: "flight-control.png"
card-image-only: true
authors:
  - celik
---

<span class="author-note">This blog post was written by Harun Çelik.</span>
<p>
Members of a COST Action can apply for national research funding that builds on the theme of their Action. In Türkiye, this route is the TÜBİTAK 2515 programme, and our project, which uses a fixed-wing unmanned aerial vehicle (UAV) at Erciyes University as a flight-test platform, was recently funded under it. The project trains a reinforcement learning controller without a model of the aircraft and flies it against a classical controller on the same aircraft. In this post, we describe the programme, the project, and what the project can offer to the working groups of InterCoML.
</p>
<p>
COST Actions fund networking, not research. The Action budget covers meetings, short-term scientific missions, training schools, and dissemination, while the research itself is funded from national or international sources (TÜBİTAK). The 2515 COST Action Members R&D Support Programme is the instrument of TÜBİTAK for this purpose.
Only researchers who are members of the Management Committee or of a Working Group of a COST Action can apply, and the proposal is expected to match the topic of their Action. The programme follows the rules of the TÜBİTAK 1001 research programme. A project can receive up to 3 million Turkish lira, excluding project incentive payments and the institutional share, and can last up to 36 months. Researchers in Türkiye who join InterCoML can therefore use the programme to fund research that feeds directly into the Action.
</p>
<p>
The project is titled “Development of a Model-Free Intelligent Flight Control System for Fixed-Wing Unmanned Aerial Vehicles and Its Comparison with a Classical Controller in Real Flight”. A control policy is trained with proximal policy optimisation (PPO) in a flight simulator, without access to a model of the aircraft, and is then deployed on the onboard computer of our UAV. The classical controller of the same aircraft serves as the baseline. Both controllers run on the same aircraft and use the same measurements, so the comparison depends on the control law alone.
</p>