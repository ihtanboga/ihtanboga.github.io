---
title: "NI Decision Map"
collection: portfolio
order: 2
hide_date: true
excerpt: "Interactive map of non-inferiority decision regions comparing dynamic and traditional margin definitions across control (DES) and experimental (DCB) event rates."
link: "/ni-scatter/"
tags:
  - "Biostatistics"
  - "Non-Inferiority"
  - "Clinical Trials"
  - "Margin Analysis"
---

NI Decision Map (Dynamic vs Traditional) is an interactive companion to [NI Margin Comparison](/myprojects/ni-margin-comparison/). It plots the DES event rate (x-axis) against the DCB event rate (y-axis) and colors each region by whether the trial would pass non-inferiority under both margin definitions, only under the dynamic (pooled-based) margin, only under the traditional (control-based) margin, or under neither. Zones are based on the upper confidence limit of the risk difference, with Traditional = DES/2 and Dynamic = f × (DES + DCB)/2.

Adjust the preservation fraction f, the sample size of each arm and the reference event rates to see how the decision boundaries shift and where the choice of margin definition changes a trial's conclusion. The observed trial result is shown as a point on the map.
