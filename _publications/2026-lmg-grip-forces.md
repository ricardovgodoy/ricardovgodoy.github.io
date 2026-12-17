---
title: "On the Impact of Different Light Wavelengths in Decoding Grip Forces for Lightmyography Controlled Prosthetic Hands"
collection: publications
layout: publication
authors: "Bonnie Guan, Ricardo V. Godoy, Minas Liarokapis"
category: manuscripts
pubtype: journal
permalink: /publication/2026-lmg-grip-forces
excerpt: "Comparison of green, near-infrared, and alternating light configurations for continuous grip-force prediction using lightmyography."
date: 2026-12-08
venue: "IEEE Access"
paperurl: 'https://ieeexplore.ieee.org/document/11845805'
tags: [biosignal, control, wearable-sensing, prosthetics]
citation: 'B. Guan, R. V. Godoy, and M. Liarokapis, "On the Impact of Different Light Wavelengths in Decoding Grip Forces for Lightmyography Controlled Prosthetic Hands," IEEE Access, 2026.'
---

Lightmyography is a human–machine interfacing technique proposed for prosthetic control, wherein light is reflected off the skin and measured by photosensors. Although lightmyography resembles forcemyography in principle, the use of light differentiates lightmyography due to the unique way light interacts with the skin. Photoplethysmography utilizes varying light wavelengths to measure heart rate and oxygen saturation, and additionally, penetration depths of light in the skin is wavelength-dependent. With this in mind, lightmyography was designed with multiple wavelengths, green and near-infrared. This study aims to explore the use of different and multiple wavelengths in the decoding of lightmyography data for predicting continuous grip forces. Four light configurations were tested: only green light, only infrared light, both green and infrared lights blinking alternately every 250 ms, and both lights blinking every 125 ms. Data was decoded using four machine learning algorithms, those being random forest, support vector regression, convolutional neural networks, and a transformer-based model. Convolutional neural networks showed best decoding performance, reaching 98.53% correlation and 96.80% accuracy under green light. Statistical testing showed that support vector regression models decoding blinking data performed poorly, with accuracy dropping from 90.43% under green light to 81.40% (p=0.0181). Upon further examination, the blinking of the lights was reflected in the results as oscillations, so no conclusion can be drawn from using multiple wavelengths. However, no significant difference was found between the single green and near-infrared wavelengths. The dataset from this study has been released for public access and further analysis.
