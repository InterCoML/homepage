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
<h2>
	The TÜBİTAK 2515 programme
</h2>
<p>
COST Actions fund networking, not research. The Action budget covers meetings, short-term scientific missions, training schools, and dissemination, while the research itself is funded from national or international sources (TÜBİTAK). The 2515 COST Action Members R&D Support Programme is the instrument of TÜBİTAK for this purpose.
Only researchers who are members of the Management Committee or of a Working Group of a COST Action can apply, and the proposal is expected to match the topic of their Action. The programme follows the rules of the TÜBİTAK 1001 research programme. A project can receive up to 3 million Turkish lira, excluding project incentive payments and the institutional share, and can last up to 36 months. Researchers in Türkiye who join InterCoML can therefore use the programme to fund research that feeds directly into the Action.
</p>
<h2>
	The project
</h2>
<p>
The project is titled “Development of a Model-Free Intelligent Flight Control System for Fixed-Wing Unmanned Aerial Vehicles and Its Comparison with a Classical Controller in Real Flight”. A control policy is trained with proximal policy optimisation (PPO) in a flight simulator, without access to a model of the aircraft, and is then deployed on the onboard computer of our UAV. The classical controller of the same aircraft serves as the baseline. Both controllers run on the same aircraft and use the same measurements, so the comparison depends on the control law alone.
</p>
<p>
We do not expect the learned controller to track better in the nominal condition, as the classical controller is tuned on a model of exactly that condition. The question is rather how much each controller loses when the aircraft departs from that condition, for instance through a change in its mass distribution. The success criteria and the sample size are declared before the flights.
A run-time safety monitor supervises every flight and returns control to the classical controller if the aircraft approaches the limits of its flight envelope.
</p>
<div id="flight-control" class="article-figure">
  <img src="{{ site.baseUrl }}/images/dissemination/flight-control.png" alt="The reinforcement learning loop of the project. The PPO algorithm trains the policy network in a flight simulator, using the state and reward of the UAV model.
">
  <p><em>Figure 1: The reinforcement learning loop of the project. The PPO algorithm trains the policy network in a flight simulator, using the state and reward of the UAV model.
</em></p>
</div>
<h2>
Contributions to the working groups
</h2>
<p>
	The project relates most directly to WG2 and WG3. WG2 applies machine learning to control problems, and the project tests a learned flight controller on a real aircraft rather than in simulation alone. WG3 designs controllers for systems whose model is unknown or only partly known. Changing the mass distribution of the aircraft moves it away from the model on which the classical controller was tuned, in a controlled and repeatable way. The flights therefore measure how far a model-free controller tolerates such a change.
	The project can also serve WG1, whose aim is reliable machine learning. After training, the learned policy is assessed with classical flying-qualities criteria that are not part of its reward. Together with the run-time safety monitor, these checks show how control-theoretic tools can bound and verify a learned controller in flight.
	For WG4, our UAV offers a real-world testbed on which methods from WG1-WG3 can be flown. The software and data released by the project can also be offered to the open repository and the Applications Library of the Action.
</p>
<h2>
	Open release and contact
</h2>
<p>
	Open release and contact
	The simulation environment, the trained policies, and the flight records will be released under open licences. Members of the Action who would like to fly their own methods on our UAV are welcome to contact us.
	The project is funded by TÜBİTAK under grant 226M617. 
</p>