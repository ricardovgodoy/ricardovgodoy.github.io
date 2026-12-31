---
title: "From Perception to Assistance: Open-Vocabulary Shared Autonomy for Robotic Manipulation"
collection: publications
authors: "Murilo Vinicius Da Silva, Matheus Hipólito Carvalho, Juliano Negri, Gustavo Jose Giardini Lahr, Ranulfo Bezerra, Ricardo V. Godoy, Marcelo Becker"
corresponding_author:
  name: "Ricardo V. Godoy"
  email: "ricardo.godoy@usp.br"
show_citation: true
category: manuscripts
pubtype: journal
youtube_embed: mSapbgkS7Kg
main_figure: /images/publications/shared-autonomy-potential-fields-main.webp
main_figure_alt: "Open-vocabulary shared-autonomy pipeline combining object grounding, obstacle mapping, potential fields, and model-predictive control."
main_figure_caption: "Perception-to-assistance pipeline for shared and autonomous robotic manipulation."
featured: true
homepage_selected: true
thumbnail: /images/projects/shared-autonomy-hero.jpg
media_webm: /images/publications/open-vocabulary-shared-autonomy.webm
media_mp4: /images/publications/open-vocabulary-shared-autonomy.mp4
media_poster: /images/publications/open-vocabulary-shared-autonomy.webp
short_contribution: "Combines target grounding, volumetric obstacle mapping, and model-predictive control to assist teleoperated reaching and grasping."
venue: 'IEEE Robotics and Automation Letters (RA-L) · Accepted'
tags: [control, manipulation, teleoperation, locomanipulation, shared-autonomy, open-vocabulary, collision-avoidance]
doi: 
projecturl: 'https://perception-to-assistance.github.io'
code: ''
permalink: /publication/2026SharedAutonomy
excerpt: 'Shared autonomy for valve manipulation and pick-and-place tasks on a quadruped mobile manipulator and a fixed-base arm.'
date: 2026-12-31
paperurl: 'https://arxiv.org/pdf/2607.17323'
bibtexurl: ''
citation: 'M. V. Da Silva, M. Hipólito Carvalho, J. Negri, G. J. Giardini Lahr, R. Bezerra, R. V. Godoy, and M. Becker, “From Perception to Assistance: Open-Vocabulary Shared Autonomy for Robotic Manipulation,” IEEE Robotics and Automation Letters, accepted for publication, 2026.'
---

Teleoperating a robotic manipulator in industrial environments demands precision that camera-based interfaces alone struggle to deliver. The operator must align the end-effector with a target in clutter, under limited depth perception, and without colliding with the surrounding structures. This paper presents a shared-autonomy framework that assists the operator throughout this process. An RGB-D camera captures the operator's arm motion without fiducials or calibration. The intended target is specified by a text prompt, grounded by a vision-language model and tracked by a video-segmentation model, resulting in a grasp frame that is continuously separated from the obstacle map. Every commanded motion is executed by a model-predictive controller that enforces collision avoidance, while a potential field corrects the operator's reference toward the grounded target during the final approach. An autonomous mode can be triggered to complete the grasp. The framework is validated on a quadruped mobile manipulator and a fixed-base arm. The interface achieves a positional RMSE of 59 mm relative to motion-capture ground truth. In an industrial valve manipulation and a pick-and-place task, the full framework succeeded in 17 of 18 trials, against 7 of 18 for the robot's joystick teleoperation, while ablating either the collision or the assistance module produced failures through complementary mechanisms, and autonomous execution succeeded in 12 of 18 trials. On the fixed-base arm, the full framework succeeded in all 12 pick-and-place trials, and on both robots it lowered the workload relative to joystick teleoperation.
