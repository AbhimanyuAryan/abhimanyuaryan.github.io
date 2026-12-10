---
layout: post
title: "Built dyad-city, a smart-city digital twin of Lisbon in Dyad"
date: 2026-12-06 09:00:00+0100
inline: false
related_posts: false
---

Built [**dyad-city**](https://github.com/aryan-juliahub/dyad-city), a Dyad component library that models Lisbon and its four western neighbours, Sintra, Cascais, Oeiras and Amadora, as one acausal model. Each of the region's 50 parishes is a `Parish` component with ports for power, water, buildings, rooftop solar, commuting and waste, covering 1,488,638 residents (INE Censos 2021).

The region compiles to a single system of equations and simulates a January week in under two minutes, with 291 tests checking conservation laws and hand-derived values.


{% include figure.liquid path="/assets/img/news/dyad_city_lisbon.png" class="img-fluid rounded z-depth-1" zoomable=true caption="dyad-city: a smart-city digital twin of Lisbon in Dyad, with its parishes, Metro lines and parish graph." %}

- [dyad-city on GitHub](https://github.com/aryan-juliahub/dyad-city)
- [Blog post: What Makes a City Smart?](/blog/2026/what-makes-a-city-smart/)
