---
layout: post
title: "What Makes a City Smart?"
date: 2026-12-06 00:00:00 +0530
description: Smart cities are more than sensors and dashboards. A look at the systems that actually make a city work — mobility, energy, water, buildings — and why trash, not electricity or transport, is the final boss. Plus how physical modeling and digital twins, including the work we're doing with Dyad, can help.
tags: julia modeling simulation Dyad smart-cities waste-management
categories: engineering
giscus_comments: true
---

<style>
.smart-wrap { display: flow-root; margin: 0.2rem 0 0.6rem; }
.smart-wrap > :first-child { margin-top: 0; }
.smart-float { width: 40%; margin: 0.3rem 0 0.8rem; }
.smart-float.right { float: right; margin-left: 1.4rem; }
.smart-float.left { float: left; margin-right: 1.4rem; }
.smart-float.wide { width: 50%; }
.smart-float.two { width: 48%; display: grid; grid-template-columns: 1fr 1fr; gap: 0.6rem; }
.smart-float figure { margin: 0; }
.smart-float img { width: 100%; height: auto; }
.smart-float.two img { aspect-ratio: 4 / 3; object-fit: cover; }
.smart-float figcaption { font-size: 0.72rem; line-height: 1.3; margin-top: 0.3rem; }
.smart-full.big figure { max-width: 100%; }
.smart-full figure { max-width: 760px; margin: 0.4rem auto 1.2rem; }
.smart-pair { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; align-items: start; margin: 0.4rem 0 1.2rem; }
.smart-pair figure { margin: 0; }
.smart-pair img { width: 100%; height: auto; }
.smart-pair figcaption { font-size: 0.72rem; line-height: 1.3; margin-top: 0.3rem; }
.smart-hero figure { max-width: 720px; margin: 0.6rem auto 1rem; }
img[data-zoomable] { cursor: zoom-in; }
.smart-float.embed { width: 48%; height: 330px; overflow: hidden; display: flex; justify-content: flex-end; }
.smart-float.embed iframe { width: 504px; height: 860px; flex: none; border: 0; border-radius: 8px; transform: scale(0.384); transform-origin: top right; }
.smart-embed { display: flex; justify-content: center; margin: 0.6rem 0 1.4rem; }
.smart-embed iframe { max-width: 100%; border: 0; border-radius: 8px; }
.smart-embed.video iframe { width: 720px; aspect-ratio: 16 / 9; height: auto; }
.smart-tweet { display: flex; justify-content: center; }
.smart-tweet > * { margin-left: auto !important; margin-right: auto !important; }
@media (max-width: 760px) {
  .smart-float, .smart-float.wide, .smart-float.two, .smart-float.embed { float: none; width: 100%; margin: 0.6rem 0 1rem; }
  .smart-float.embed { height: auto; overflow: visible; display: block; }
  .smart-float.embed iframe { width: 100%; transform: none; }
  .smart-pair { grid-template-columns: 1fr; }
}
</style>

What's the first thing that comes to mind when you hear "smart cities"? I asked that question on X yesterday, with Lisbon as the example, and linked a project I have been building to try to answer it: [dyad-city](https://github.com/aryan-juliahub/dyad-city), a digital twin of Lisbon and its four western neighbours, written as one model in Dyad.

When people say "smart city," they often mean a dashboard: traffic cameras, parking sensors, an app that tells you when the next bus arrives. Those things matter, but they are not what makes a city smart.

<div class="smart-tweet" markdown="0">
<blockquote class="twitter-tweet" data-dnt="true"><p lang="en" dir="ltr">What&#39;s the first thing that comes to mind when you hear &quot;Smart Cities&quot;?  <a href="https://x.com/hashtag/Lisbon?src=hash&amp;ref_src=twsrc%5Etfw">#Lisbon</a> <a href="https://x.com/EU_Commission?ref_src=twsrc%5Etfw">@EU_Commission</a>  <a href="https://t.co/NPGHGWwlbi">https://t.co/NPGHGWwlbi</a></p>&mdash; Abhimanyu ARYAN ♡ (@theabhimanyu) <a href="https://x.com/theabhimanyu/status/2130787206185066561?ref_src=twsrc%5Etfw">December 9, 2026</a></blockquote>
</div> <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

A city is a collection of physical systems: roads and rails, power and heat, water, buildings. Sensors tell you what is happening now. They cannot tell you what happens if you add a thousand EV chargers to a feeder. For that you need models of the underlying physics. I work on Dyad, a tool for physics-based modeling, and lately I think about cities the same way.

A 2018 [McKinsey Global Institute report](https://www.mckinsey.com/capabilities/operations/our-insights/smart-cities-digital-solutions-for-a-more-livable-future) found that smart-city applications, used well, could improve key quality-of-life indicators by 10 to 30 percent: shorter commutes, fewer crimes, fewer emissions. That is a ceiling, not a guarantee. The goal is not to deploy technology, but to make a city easier and safer to live in.

## The idea is still evolving

<div class="smart-wrap" markdown="1">
<div class="smart-float left" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/street_rua_augusta.jpg" title="Rua Augusta, Lisbon" caption="The third layer is people: Rua Augusta in central Lisbon. Photo by Philip Mallis, <a href='https://commons.wikimedia.org/wiki/File:Pedestrian_crossing_on_Rua_Augusta_looking_north_in_Lisbon,_Portugal_(55102335688).jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Smart-city projects used to be back-office efficiency programs or greenfield showcases. After a decade of trial and error, McKinsey says, strategies start with people, not technology, and the IEEE's [overview of the same question](https://innovationatwork.ieee.org/what-makes-a-city-smart/) agrees: the useful work is weaving better systems into the cities we already have.

McKinsey describes three layers that must work together: sensors and networks, applications that turn data into action, and actual use by agencies and residents. A city can buy the first two and still fail the third.

</div>

## The systems that make a city work

### Mobility

<div class="smart-wrap" markdown="1">
<div class="smart-float right two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/mobility_tram28.jpg" title="Tram 28, Lisbon" caption="Lisbon's tram 28. Photo by Yvesdebxl, <a href='https://commons.wikimedia.org/wiki/File:Le_tram_28.jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/mobility_ev_charger.jpg" title="EV charging posts, Avenida da Liberdade" caption="EV charging posts on Avenida da Liberdade. Photo by Joehawkins, <a href='https://commons.wikimedia.org/wiki/File:Posto_de_carregamento,_Avenida_da_Liberdade.jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

McKinsey estimated that smart-mobility applications could cut commuting times by 15 to 20 percent by 2025. Underneath the apps sits a quieter physical problem: electrification. Add EV and bus-depot chargers without understanding the feeder they sit on, and you can create a peak you cannot serve.

</div>

### Energy and the grid

<div class="smart-wrap" markdown="1">
<div class="smart-float left two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/energy_substation.jpg" title="Electrical substation near Portimão" caption="An electrical substation near Portimão, Portugal. Photo by Ajpvalente, <a href='https://commons.wikimedia.org/wiki/File:Subestacao_de_Portimao_-_29.01.2025.jpg'>CC BY 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/energy_wind.jpg" title="Madrinha wind farm, Portugal" caption="Madrinha wind farm in Monchique, Portugal. Photo by Jules Verne Times Two, <a href='https://commons.wikimedia.org/wiki/File:Madrinha_wind_farm,_Via_Algarviana,_Monchique,_Portugal_(PPL1-Corrected)_julesvernex2.jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Buildings, lighting, transit and vehicles all pull from one energy system. McKinsey found that building automation, dynamic pricing and some mobility tools could together cut greenhouse-gas emissions by 10 to 15 percent. Whether that potential materializes or leaks away depends on microgrids, district energy and how a building's HVAC interacts with the grid.

</div>

### Water

<div class="smart-wrap" markdown="1">
<div class="smart-float right two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/water_aqueduct.jpg" title="Inside the Águas Livres Aqueduct" caption="Inside the Águas Livres Aqueduct, part of Lisbon's historic water supply. Photo by Terry Kearney, <a href='https://commons.wikimedia.org/wiki/File:%C3%81guas_Livres_Aqueduct_Lisbon_(10067482535).jpg'>CC0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/water_reservoir.jpg" title="Mãe d'Água reservoir, Lisbon" caption="The Mãe d'Água das Amoreiras reservoir in Lisbon, now the Museu da Água. Photo by Philip Mallis, <a href='https://commons.wikimedia.org/wiki/File:Exterior_of_the_Mae_d%27Agua_das_Amoreiras_Reservoir_-_Museu_da_Agua_(Museum_of_Water)_in_Lisbon,_Portugal_(55118258076).jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Water networks are easy to ignore until they fail. Pumps, pipes and plants are spread out and poorly instrumented, and utilities rarely have the clean failure history that data-only maintenance wants. Physics-based models start from how a pump should behave and refine it with the telemetry you have, so you can get ahead of failures without waiting years.

</div>

### Buildings

<div class="smart-wrap" markdown="1">
<div class="smart-float left two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/buildings_alfama.jpg" title="Alfama rooftops, Lisbon" caption="Alfama's old rooftops, looking toward the Tagus. Photo by Dale Cruse, <a href='https://commons.wikimedia.org/wiki/File:Alfama_Rooftops_and_Tagus_River_View,_Lisbon_(54733828355).jpg'>CC BY 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/buildings_office.jpg" title="Office complex in Alcântara, Lisbon" caption="A modern office complex in Lisbon's Alcântara district. Photo by Dale Cruse, <a href='https://commons.wikimedia.org/wiki/File:Cloudflare_and_EY_Office_Complex_%E2%80%93_Modern_Architecture_in_Alc%C3%A2ntara,_Lisbon_(54708346011).jpg'>CC BY 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Buildings are where people spend most of their time and where much urban energy goes. HVAC mixes thermodynamics, fluids, electricity and control. A building you can simulate through a heat wave or a retrofit is in a different category from one with a dashboard of setpoints.

</div>

### Public safety and emergency response

<div class="smart-wrap" markdown="1">
<div class="smart-float right two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/safety_fire.jpg" title="Lisbon fire engine" caption="A Lisbon fire engine on Rua do Alecrim. Photo by Sonse, <a href='https://commons.wikimedia.org/wiki/File:Bombeiros_Lisboa,_fire_truck_(50653680958).jpg'>CC BY 2.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/safety_emergency.jpg" title="INEM ambulance, Lisbon" caption="An INEM ambulance speeding through Lisbon. Photo by Pedro Simões, <a href='https://commons.wikimedia.org/wiki/File:Health_emergency_car_speeding_in_Lisbon.jpg'>CC BY 2.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

McKinsey estimated that applications could cut deaths from homicide, road traffic and fires by 8 to 10 percent and emergency response times by 20 to 35 percent. It is also explicit that data-driven policing must protect civil liberties. The physical parts, such as signal preemption and reliable power for critical facilities, can be designed and tested. The surveillance questions are social and legal, and should stay that way.

</div>

### Data and connectivity

<div class="smart-wrap" markdown="1">
<div class="smart-float left two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/data_sensor.jpg" title="Parking sensor in a road" caption="A parking sensor set into the road, from a trial in Portsmouth, UK (cropped). Photo by Tim Sheerman-Chase, <a href='https://commons.wikimedia.org/wiki/File:Parking_sensor,_Portsmouth.jpg'>CC BY 2.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/data_map.jpg" title="Carris bus and tram map, Lisbon" caption="Lisbon's bus and tram network on a Carris map: every route is data that must join up with the rest (cropped). Photo by Philip Mallis, <a href='https://commons.wikimedia.org/wiki/File:Carris_bus_and_tram_map_of_Lisbon,_Portugal_(55068053419).jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

None of these systems works without sensors, networks and applications. This is the layer most vendors lead with, and where cities get stuck: data means little unless it is connected to a model of the system it came from, and residents trust how it is used.

</div>

## The hard parts

<div class="smart-wrap" markdown="1">
<div class="smart-float right" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/hard_cctv.jpg" title="Surveillance camera" caption="A surveillance camera on a building wall. Photo by Ivan Radic, <a href='https://commons.wikimedia.org/wiki/File:Surveillance_camera_on_a_building_wall_recording_the_activity_in_a_pedestrian_area_(51166574352).jpg'>CC BY 2.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Three problems show up in almost every serious discussion, including the IEEE piece.

**Privacy.** An instrumented city collects data on where people go and what they use. Engineering knowledge plus a few measurements can reduce the pressure to put a sensor on everything.

**Interoperability.** Mobility, energy, water and buildings belong to different agencies and vendors. A twin that cannot talk to the rest of the stack is another silo, so open formats and plain-text models in version control matter.

**Cost.** It is cheaper to try a charging depot, a pump replacement or an HVAC retrofit in simulation than to discover the mistake in the street.

</div>

## Where modeling, simulation, and digital twins fit

<div class="smart-wrap" markdown="1">
<div class="smart-float left" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/architecture.png" title="DyadCity architecture" caption="The city composes parishes, parishes compose subsystems, and subsystems meet through typed Dyad connectors. From <a href='https://github.com/aryan-juliahub/dyad-city'>dyad-city</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

I'm building Dyad as an environment for physics-based modeling, with an AI agent that goes from a description of a system to a model you can inspect, simulate and refine. It is built on Julia and the SciML ecosystem. You connect components by their physics, and a compiler checks units, connections and conservation laws, so impossible models fail before you simulate. Models are plain-text `.dyad` files you can review like any codebase.

A twin is only useful if it is calibrated to measured data and kept up to date, and where physics runs out you can embed neural components or train fast surrogates.

I do not think you should model a whole city as one giant diagram. The realistic picture is a library of system models (a feeder and its chargers, a pumping station, a school HVAC plant) that can be composed and calibrated, and used live rather than once in a consultant's report.

</div>

## Lisbon in one model: dyad-city

<div class="smart-wrap" markdown="1">
<div class="smart-float right" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/lisbon_day.gif" title="A Monday in Lisbon, simulated by dyad-city" caption="One simulated Monday in Lisbon: people present per resident (left) and net electrical load (right), hour by hour. Map data © OpenStreetMap contributors (ODbL). From <a href='https://github.com/aryan-juliahub/dyad-city'>dyad-city</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

[dyad-city](https://github.com/aryan-juliahub/dyad-city) is my attempt to see how far composition goes for a real city: a Dyad library for Lisbon, Sintra, Cascais, Oeiras and Amadora. Each of the region's 50 parishes is a `Parish` component with ports for power, water, people and waste, home to 1,488,638 residents (2021 census). Feeders, water mains, transport links and collection routes join them into one model, using public census, energy and utility data.

Because the subsystems share one set of equations, you can ask questions that cross them. In a simulated heatwave, Lisbon's peak load moves to midday while its neighbours still peak in winter. At weekday 13:00 the model puts about 124,000 commuters in Lisbon, close to the census figure of 124,316.

</div>

<div class="smart-wrap" markdown="1">
<div class="smart-float left" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/waste.png" title="Waste in street bins for four Lisbon parishes" caption="Bins fill through the day and are emptied overnight. From <a href='https://github.com/aryan-juliahub/dyad-city'>dyad-city</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Waste is in the same model: street bins fill through the day and are emptied between 21:00 and 05:00, and the waste goes on to the Valorsul and Tratolixo plants.

This is a model, not a deployment. The physics of bins filling and trucks hauling can be written down. Whether households sort, and whether anyone buys what they sorted, is about behavior, and needs a different kind of model.

</div>

## Adding the people: dyad-agents

<div class="smart-wrap wide" markdown="1">
<div class="smart-float right" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/dyad_agents_day.gif" title="A simulated weekday in Lisbon, from dyad-agents" caption="A simulated weekday in Lisbon, 06:00 to 06:00: cars, Metro, buses, taxis, vans, ambulances and waste trucks on the road network (10% synthetic population, counts ×10). Map data © OpenStreetMap contributors (ODbL). From <a href='https://github.com/aryan-juliahub/dyad-agents'>dyad-agents</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

How people behave is an agent-based problem, not a physics problem, so I started a second project: [dyad-agents](https://github.com/aryan-juliahub/dyad-agents), a MATSim-style simulator in Julia. People follow daily activity plans through a queue-based traffic model, ride Metro trains and buses on real timetables, and change routes from day to day. Waste trucks, delivery vans, taxis and ambulances share the same roads. In the Lisbon scenario it can run live against dyad-city: people moving change the electrical load, and a grid fault puts traffic lights out and stops the Metro.

Two results so far, both from simulation and not from a real deployment. Dispatching waste trucks predictively instead of on fixed rounds drives 11 percent more truck-km, but needs 24 percent fewer container services and cuts overflow bin-hours by 33 percent. Giving emergency vehicles priority on the road cuts mean response time from 5.70 to 3.60 minutes, and raises the share arriving within 8 minutes from 86.9 to 97.5 percent.

</div>

## Why Julia and Dyad?

<div class="smart-wrap" markdown="1">
<div class="smart-float right" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/blackhole_m87.jpg" title="The black hole at the center of Messier 87" caption="The first image of a black hole, M87*, made by the Event Horizon Telescope in 2019. Reconstructing it took extensive computation, and Julia is now part of that software stack. Image: Event Horizon Telescope, <a href='https://commons.wikimedia.org/wiki/File:Black_hole_-_Messier_87_crop_max_res.jpg'>CC BY 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

A city generates data at a scale that is hard to picture: every meter, sensor, trip and bin, across every parish, hour after hour. Working with it needs a language that is fast but also interactive, the way Python is. Python is wonderful for exploring data, but at this scale it starts to give up. Julia was designed for scale. Paul Tiede's JuliaCon 2026 keynote, [Resolving the Edge of the Universe: Imaging Black Holes with Julia](https://pretalx.com/juliacon-2026/talk/XSYZLV/), shows what that means in practice: Julia's speed, flexibility and composability made it a core part of the Event Horizon Telescope software stack, and it will form the foundation of the analysis pipeline for the Black Hole Explorer, a NASA space mission concept. Dyad is built on Julia, so that scale carries into the models. And Julia keeps getting faster: [Julia 1.13](https://www.linkedin.com/feed/update/urn:li:activity:7503835234065584128/) precompiles packages about 30% faster and starts about 20% faster than 1.12, with a smarter garbage collector and better multithreading.

</div>

Want to try it yourself? Download [Julia](https://julialang.org/downloads/) and [Dyad](https://juliahub.com/products/dyad).

A smart city is not just about building pretty cities. It is also about climate, meaning preparing for it: heatwaves, droughts and floods that a city has to plan for. The [JuliaClimate](https://github.com/JuliaClimate) community builds Julia tools for climate science, from analyzing climate data to simulating ocean and atmosphere trajectories.

It is also about learning geography. Where people live, how the land rises and falls, and where rivers and coastlines run all shape how a city works. [JuliaGeo](https://github.com/JuliaGeo) is a community of researchers and engineers working with spatial data in Julia, with packages for maps, projections, shapefiles and satellite data formats.

<div class="smart-pair">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/climate_drought_bridge.jpg" title="Bridge exposed by drought at the Pego do Altar reservoir" caption="A 19th-century bridge, normally submerged in the Pego do Altar reservoir, exposed during a severe drought in Santa Susana, Portugal. Photo by Jules Verne Times Two, <a href='https://commons.wikimedia.org/wiki/File:19th_century_bridge_submerged_in_the_Pego_do_Altar_reservoir,_here_exposed_during_a_severe_drought,_Santa_Susana,_Portugal_julesvernex2.jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/lisbon_topo_map.png" title="Topographic map of the Lisbon metropolitan area" caption="Topographic map of the Lisbon metropolitan area. Map by Rúdisicyon, <a href='https://commons.wikimedia.org/wiki/File:%C3%81rea_Metropolitana_de_Lisboa_topographic_map.svg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

## Why cities fail: the final boss is trash

Electricity is easy. Transportation is easy. I don't mean simple, but they are engineering problems we know how to write down: well-understood physics, centralized operators, a metered commodity.

Trash is the final boss. Waste is decentralized and behavioral: millions of daily decisions about what to buy, throw away and sort, plus an informal sector most dashboards barely see. It is a logistics, land-use, chemistry and market problem at once.

The scale is not a side issue. The World Bank's [*What a Waste 3.0*](https://datatopics.worldbank.org/what-a-waste/trends_in_solid_waste_management.html) estimates the world generated 2.56 billion tonnes of municipal solid waste in 2022, heading for 3.86 billion by 2050, and about 30 percent is still openly dumped or left uncollected. In South Asia only about 67 percent is collected, and informal workers play a central role in collection and sorting. Waste produced an estimated 1.28 billion tonnes of CO₂ equivalent in 2022, mostly methane from landfills and dumps.

<div class="smart-full">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/trash_ghazipur.jpg" title="Workers on the Ghazipur landfill, Delhi" caption="Workers on top of the Ghazipur landfill in Delhi, 2013. Photo by FacetsOfNonStickPans, <a href='https://commons.wikimedia.org/wiki/File:Workers_on_top_of_Ghazipur_landfill_2013.jpg'>CC BY-SA 4.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Sensors can help. A [Lenovo account of Barcelona](https://news.lenovo.com/smart-city-solutions-supercharge-environmental-efforts/) describes intelligent bins that move waste through vacuum pipes underground, so the city can monitor fill levels. That is real infrastructure, but a smarter bin does not sort a household's waste, create a buyer for mixed plastic, or fix a dump that was never a sanitary landfill.

<div class="smart-full big">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/trash_lisbon_bins.jpg" title="Semi-underground waste bins, Lisbon" caption="Semi-underground sorting bins in Lisbon. Photo by Sharon Hahn Darlin, <a href='https://commons.wikimedia.org/wiki/File:Lisbon,_Portugal_-_Separate_bins.jpg'>CC BY 2.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

### How Singapore deals with trash

<div class="smart-wrap" markdown="1">
<div class="smart-float left" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/singapore_senoko_wte.jpg" title="Senoko waste-to-energy plant, Singapore" caption="The Senoko waste-to-energy plant, one of Singapore's waste incinerators that generate electricity. Photo by MapStaringEnthusiast, <a href='https://commons.wikimedia.org/wiki/File:Senoko.jpg'>CC0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

One of the most striking answers comes from Singapore. A [Medium article](https://medium.com/techtalkers/how-singapore-deals-with-trash-d12e236f81fe) describes a city that burns its waste, sends the ash to an offshore island, and makes electricity along the way. Official figures from the National Environment Agency (NEA) show how it works and where the limits are.

With almost no land to spare, Singapore moved from landfills to waste-to-energy incineration. Waste not recycled goes to one of four plants and is burned at 850 to 1,000 °C, making steam for turbines. Incineration cuts the volume by about 90 percent, which keeps the country's only landfill going ([NEA](https://www.nea.gov.sg/service-and-information/waste-management/solid-waste-management-infrastructure-in-singapore)).

</div>

<div class="smart-wrap" markdown="1">
<div class="smart-float right two" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/singapore_semakau_transfer.jpg" title="A building at Semakau Landfill" caption="A building at Semakau Landfill, seen from the water, November 2006. Photo by Sengkang, <a href='https://commons.wikimedia.org/wiki/File:Pulau_Semakau_32,_Nov_06.JPG'>copyrighted free use, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/singapore_semakau_bund.jpg" title="Rock bund at Semakau Landfill" caption="The rock bund that encloses a landfill cell at Semakau, November 2006. Photo by Sengkang, <a href='https://commons.wikimedia.org/wiki/File:Pulau_Semakau,_panorama,_Nov_06.jpg'>copyrighted free use, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

The ash and non-burnable waste go by barge to Semakau Landfill, an offshore landfill enclosed by rock bunds. In 2025 it received an average of 1,994 tonnes a day, and NEA expects it to last until 2035 and beyond.

</div>

<div class="smart-wrap" markdown="1">
<div class="smart-float left" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/singapore_recycling_2025.png" title="Singapore waste generated and recycled by type, 2025" caption="Waste generated and recycled in Singapore in 2025, by type. Chart drawn from NEA's 2025 waste statistics." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Recycling is the other half. In 2025 Singapore generated about 7.0 million tonnes of solid waste and recycled 52 percent. Metals and construction debris reached 99 percent, but plastics only 4 percent and food waste 18 percent. Households recycled just 11 percent, against 67 percent for the non-domestic sector ([NEA waste statistics](https://www.nea.gov.sg/docs/default-source/default-document-library/waste-and-recycling-statistics-2015-to-2025.pdf)).

Singapore shows a city can engineer its way through the disposal end. It does not show the problem is solved: the landfill has a finite life, and the low household rate is a reminder that what happens before the truck arrives depends on millions of individual choices.

</div>

This is where modeling still has something to offer, if we are honest about its limits. You can simulate a collection fleet, model landfill gas and leachate as physics, and keep a digital twin of a transfer station calibrated to data. I won't claim Dyad or any tool will "solve" municipal waste, because the hard part is human: habits, informal livelihoods and markets. But if electricity and transport improved because we could simulate them before pouring concrete, waste deserves the same kind of model, not just a dashboard that tells you the bin is full.

## Closing

<div class="smart-wrap" markdown="1">
<div class="smart-float right" markdown="0">
{% include figure.liquid loading="eager" path="assets/img/posts/what-makes-a-city-smart/closing_garbage.jpg" title="Overflowing bin, Terreiro do Paço, Lisbon" caption="An overflowing bin at Terreiro do Paço, Lisbon. Photo by Pedro Ribeiro Simões, <a href='https://commons.wikimedia.org/wiki/File:Garbage_(50013997961).jpg'>CC BY 2.0, via Wikimedia Commons</a>." class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

A smart city is not a city with more sensors. It is a city that uses data and models, carefully and with residents in mind, to make the systems people depend on work better: getting across town, keeping the lights on, delivering clean water, and taking out the trash without poisoning the air and groundwater. If you cannot simulate how energy, water, air and waste actually move through the city, you are flying on dashboards alone.

The final test is not whether the traffic lights are smart. It is whether the city can still function on a Monday morning when the bins are full. Electricity and transportation will not be what breaks a city first. Trash will.

</div>


## A final note: use Julia 1.13 or later

If you try any of this, use Julia 1.13 or later only. It precompiles packages about 30% faster and starts about 20% faster than 1.12, with a smarter garbage collector and better multithreading. [Viral B. Shah's announcement](https://www.linkedin.com/posts/viralbshah_julia-113-highlights-activity-7503812170841923584-7cYw) lists the highlights:

- **Faster:** about 30% quicker precompilation and 20% quicker startup than 1.12.
- **JuliaC:** smaller standalone binaries through better code trimming.
- **Better REPL:** fuzzy history search and built-in syntax highlighting.
- **Reliable Ctrl-C:** scheduler fixes make interrupts work again.
- **Faster packages:** .zstd downloads and quicker `Pkg.test`.
- **Juliaup GUI:** manage Julia versions from a graphical app.

Julia has come a long way. If you carry baggage from slower versions you used years ago, I'm sorry about that. Give it one more chance. This video is a good place to start again:

<div class="smart-embed video" markdown="0">
<iframe src="https://www.youtube-nocookie.com/embed/kKuv2FRiqdE" title="The Language Almost Nobody Uses (CodeSource)" frameborder="0" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## References

1. Woetzel, Remes, Boland, et al. "[Smart cities: Digital solutions for a more livable future](https://www.mckinsey.com/capabilities/operations/our-insights/smart-cities-digital-solutions-for-a-more-livable-future)." McKinsey Global Institute, June 5, 2018.
2. IEEE Innovation at Work. "[What Makes a City Smart?](https://innovationatwork.ieee.org/what-makes-a-city-smart/)"
3. Lenovo StoryHub. "[Smart city solutions can supercharge environmental efforts in cities both old and new](https://news.lenovo.com/smart-city-solutions-supercharge-environmental-efforts/)." July 17, 2023.
4. World Bank. [*What a Waste 3.0: Global Snapshot of Solid Waste Management toward Circularity until 2050*](https://datatopics.worldbank.org/what-a-waste/trends_in_solid_waste_management.html).
5. Aryan, Abhimanyu. "[dyad-city: Lisbon as a smart-city digital twin in Dyad](https://github.com/aryan-juliahub/dyad-city)." GitHub.
6. Vemuri, Vrishak. "[How Singapore Deals With Trash](https://medium.com/techtalkers/how-singapore-deals-with-trash-d12e236f81fe)." TechTalkers, Medium, August 20, 2021.
7. National Environment Agency, Singapore. "[Solid waste management infrastructure in Singapore](https://www.nea.gov.sg/service-and-information/waste-management/solid-waste-management-infrastructure-in-singapore)."
8. National Environment Agency, Singapore. "[Waste statistics and recycling rates, 2015 to 2025](https://www.nea.gov.sg/docs/default-source/default-document-library/waste-and-recycling-statistics-2015-to-2025.pdf)."
9. Aryan, Abhimanyu. "[dyad-agents: agent-based city simulation, co-simulated with Dyad](https://github.com/aryan-juliahub/dyad-agents)." GitHub.
10. Tiede, Paul. "[Resolving the Edge of the Universe: Imaging Black Holes with Julia](https://pretalx.com/juliacon-2026/talk/XSYZLV/)." Keynote, JuliaCon 2026, August 12, 2026.
11. [JuliaClimate](https://github.com/JuliaClimate). GitHub.
12. [JuliaGeo](https://github.com/JuliaGeo). GitHub.
13. Shah, Viral B. "[Julia 1.13 is officially here!](https://www.linkedin.com/posts/viralbshah_julia-113-highlights-activity-7503812170841923584-7cYw)" LinkedIn, September 10, 2026.
14. CodeSource. "[The Language Almost Nobody Uses](https://www.youtube.com/watch?v=kKuv2FRiqdE)." YouTube.
