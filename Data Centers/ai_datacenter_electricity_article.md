---
title: "The Electricity Demands of AI Data Centers: What They Mean for Power Grids, and for Pakistan"
slug: "ai-data-centers-electricity-demand-pakistan"
description: "A review of how AI data centers use electricity and strain power grids across long-term planning, short-term operation and real-time stability, based on a peer-reviewed study by researchers at Texas A&M and Harvard, applied to Pakistan's surplus capacity, solar boom and 2,000 MW allocation for AI data centers and bitcoin mining."
category: "AI Infrastructure & Energy Systems"
tags: "AI data centers, electricity demand, power grid, grid stability, demand response, data center cooling, PUE, Pakistan electricity, NEPRA, capacity payments, rooftop solar, energy policy"
---

# The Electricity Demands of AI Data Centers: What They Mean for Power Grids, and for Pakistan

**By Umar Rashid, PhD.** Umar is an Assistant Professor of Electrical Engineering at the University of Engineering and Technology, New Campus, Lahore where his research spans system design through optimal parameterization, with a focus on AI, wireless networks, and security. ([Google Scholar profile](https://scholar.google.com/citations?hl=en&user=yK_L9esAAAAJ&view_op=list_works&sortby=pubdate))

## Introduction

Every time someone asks a chatbot a question, a rack of processors somewhere draws a little extra power from the grid. A single question uses very little power. But billions of them every day, plus the weeks of nonstop computation needed to train the models in the first place, now add up to one of the fastest growing sources of electricity demand in the world.

A recent study on electricity consumption and impacts of AI data centers by Xin Chen et al. <sup><a href="https://www.sciencedirect.com/science/article/pii/S2950160126000458" target="_blank">[1]</a></sup>, gives one of the clearest overviews so far of this problem from the grid's side. It explains how AI data centers are built, how their power use behaves across the life of a model, what that behavior does to power systems over timescales from decades to fractions of a second, and what grid operators, data center owners, and even ordinary AI users can do about it.

This article walks through the main findings of that paper and then applies them to Pakistan, a country that announced in 2025 that it would set aside 2,000 MW of electricity for AI data centers and bitcoin mining. Pakistan's power sector has an unusual mix of problems: too much contracted capacity, too little grid demand, a transmission network that is already congested, and a rooftop solar boom that official statistics barely capture. 

## Why AI Data Centers Are a New Kind of Load

A traditional data center handles a steady, predictable workload on mostly CPU-based servers. An AI data center is built to train and run large models on dense clusters of GPUs and TPUs, and that changes almost everything about how it uses power. Table 1 summarizes this comparison.

**Table 1. Traditional versus AI data centers (adapted from Table I of Chen et al. [1])**

| Feature | Traditional data center | AI data center |
|---|---|---|
| Primary functions | General IT services: web hosting, databases, email, cloud storage, backup | Training, fine-tuning and inference of AI models such as LLMs and generative AI |
| Workload pattern | Stable and predictable | Dynamic, bursty, data-intensive, hard to predict |
| Compute hardware | Mostly CPUs, some GPUs | Dense GPU and TPU clusters |
| Rack power density | 7 to 10 kW per rack | 30 kW to over 100 kW per rack |
| Storage | Mix of HDD and SSD | Very high-throughput SSD/NVMe with parallel file systems |
| Networking | Standard Ethernet | Ultra-high-bandwidth, low-latency links (InfiniBand, NVLink) |
| Cooling | Mostly air cooling | Liquid cooling (direct-to-chip or immersion) or hybrid |
| Facility design | Mixed workloads, standard floor loading | Reinforced structures for heavy racks and cooling equipment |

There are four major features that make AI data centers distinctive from the grid's point of view.

**High power density.** A ChatGPT query is estimated to use about 2.9 Wh of electricity, close to ten times the 0.3 Wh of a regular Google search. A standard server rack draws 7 to 10 kW. An AI rack can draw 30 to more than 100 kW; NVIDIA's GB200 NVL72 system reaches about 120 kW per rack. Modern hyperscale AI facilities typically contract for more than 100 MW, and some new campuses are planned at the gigawatt scale.

**Fast and large variability.** AI workloads can swing sharply in very short periods. Large GPU clusters can change their power draw by hundreds of megawatts within seconds.

**A grid interface built from power electronics.** AI data centers connect to the grid through power electronic converters rather than spinning motors. These converters have low inertia, respond very fast, and inject harmonic distortion, so at large scale they can threaten grid stability and power quality.

**Geographic concentration.** Data centers cluster where electricity is cheap and land, water, and supportive policy are available. In the United States, fifteen states accounted for about 80% of data center demand in 2023.

<figure align="center">
<img src="figures/fig01_challenges_solutions.png" alt="Grid challenges posed by AI data centers across three timescales, and solutions from the grid, data center, and user sides" width="800" />
</figure>

The figure above describes challenges arranged by timescale on top, and solutions grouped by who can act on them below.

## Inside an AI Data Center

To understand why these facilities behave the way they do, it helps to follow the electricity from the grid to the chip.


<figure align="center">
<img src="figures/fig02_architecture.png" alt="Typical electrical architecture of an AI data center" width="800" />
</figure>

As shown in the diagram above, power arrives from the utility grid at medium or high voltage. In the United States this ranges from about 13.2 kV for small sites under 10 MW to 115 to 230 kV for hyperscale sites above 100 MW. An automatic transfer switch (ATS) selects between the grid and on-site backup generation. Step-down transformers bring the voltage to around 480 V. An uninterruptible power supply (UPS) sits in the path to bridge the gap between a grid outage and the moment backup generators come online; a double-conversion UPS rectifies AC to DC, keeps a battery bank charged, and inverts back to AC. Power distribution units (PDUs) then feed the server racks, where a power factor correction (PFC) rectifier and DC-DC converters deliver clean DC power to CPUs, GPUs, TPUs, storage, and networking equipment. A large cooling system runs alongside, removing the heat those chips produce.

The study summarizes the electrical infrastructure as three layers:

**Table 2. Electric power infrastructure in AI data centers (adapted from Table II of Chen et al. [1])**

| Component | Function | Key equipment | Details |
|---|---|---|---|
| Grid power supply | Primary source | Switchgear, step-down transformers, PDUs, power converters | Connected at 13.2 to 230 kV, stepped down to 480/415 V, with redundant feeders for reliability |
| UPS | Instant power during interruptions | VRLA, lithium-ion or solid-state batteries, flywheels | Carries the load until backup starts; can support demand response |
| Backup generation | Power during grid outages | Diesel generators, solar PV, hydrogen fuel cells | Supports critical IT and cooling loads via automatic transfer |

Cooling deserves special attention because it is the second-largest consumer of electricity in the building. Air cooling is cheap and simple but struggles above roughly 20 to 30 kW per rack. Liquid cooling, either by pumping coolant through cold plates on the chips (direct-to-chip) or by submerging whole servers in dielectric fluid (immersion), handles far higher densities. Hybrid systems mix the two.

**Table 3. Cooling techniques for AI data centers (adapted from Table III of Chen et al. [1])**

| Cooling method | Heat density suitability | PUE range | Pros | Cons |
|---|---|---|---|---|
| Air cooling | Low to moderate | about 1.1 to 2.9 | Simple, low cost, widely used | Poor efficiency above about 30 kW per rack |
| Direct-to-chip liquid | High | about 1.1 to 1.3 | Excellent heat transfer for dense AI loads | Needs plumbing; risk of leaks |
| Immersion | Very high (above 50 kW per rack) | about 1.02 to 1.04 | Ultra-efficient, quiet, compact | Redesign needed, fluid cost, special hardware |
| Hybrid | Medium to high | about 1.34 to 1.38 | Flexible, fits existing setups | System integration complexity |

PUE, or Power Usage Effectiveness, is the standard efficiency metric: total facility electricity divided by the electricity used by IT equipment. A value of 1.0 would mean every watt goes into computation. Typical enterprise data centers sit around 1.5 to 1.6, while large modern facilities report below 1.3; Google reports a fleet-wide trailing average of 1.09, and Meta reports 1.08.

## How Much Electricity Are We Talking About?

The International Energy Agency estimates that data centers worldwide used about 415 TWh of electricity in 2024, roughly 1.5% of global electricity consumption. The IEA projects this will more than double to around 945 TWh by 2030, with AI as the main driver.

<figure align="center">
<img src="figures/fig06_global_and_lifecycle.png" alt="Global data center electricity use and the share of AI computing energy by stage" width="800" />
</figure>


Inside a facility, IT equipment typically accounts for 40 to 50% of total electricity in a conventional data center, cooling for 30 to 40%, and lighting, offices, security and other supporting systems for the remaining 10 to 30%. In AI data centers the IT share is usually above 60%, because GPU racks are so power hungry and liquid cooling is more efficient.

<figure align="center">
<img src="figures/fig13_regions_structure.png" alt="Regional split of global data center demand and the electricity structure inside a facility" width="800" />
</figure>

## How AI Workloads Use Power, Stage by Stage

One of the most useful parts of the study is its breakdown of power use across the four stages of an AI model's life: preparation, training, fine-tuning, and inference. According to EPRI estimates cited in the paper, inference accounts for about 60% of AI computing energy, training about 30%, and preparation plus fine-tuning the remaining 10%.

**Preparation.** This covers designing the model and collecting, cleaning and tokenizing terabytes of training data. The work is widely dispersed and hard to measure, but it matters: data-centric techniques such as removing redundant samples can cut training energy by more than 90% in some experiments.

**Training.** This is the most intensive stage. Hardware runs near peak for days or weeks. Training GPT-3 is estimated to have used 1.29 GWh over about 14.8 days on 10,000 NVIDIA V100 GPUs. GPT-4 is estimated to have required more than 50 GWh, about 40 times more. Training load has four typical features: an initial ramp-up, a long period of constant high demand, rapid large swings when the cluster alternates between computing and communicating, and a heavy cooling load. Power-capping GPUs has been shown to cut training energy by about 15% with only a small increase in run time.

**Fine-tuning.** Adapting a pre-trained model to a specific task needs far less energy than training from scratch, but the load is burstier, with short spikes during forward and backward passes, validation and hyperparameter searches. Because many organizations fine-tune many models, the total can be significant; the paper notes that pre-training BERT used energy equivalent to roughly 400 to 45,000 fine-tuning runs.

**Inference.** Answering user requests is the least energy-intensive stage per query but runs continuously at enormous scale, which is why it dominates the total. Energy per query varies widely with model size and prompt length.

<figure align="center">
<img src="figures/fig07_energy_per_query.png" alt="Estimated electricity per query for a web search and several AI models" width="800" />
</figure>


For a long prompt, the study cites estimates of 39.2 Wh for GPT-o3, 33.6 Wh for DeepSeek-R1 and 30.5 Wh for GPT-4.5, compared with 0.45 Wh for GPT-4.1 Nano and 0.3 Wh for a Google search. That is a difference of almost 100 times between a small and a large model on the same kind of task.

<figure align="center">
<img src="figures/fig03_load_patterns.png" alt="Illustrative GPU power patterns during training, fine-tuning and inference" width="800" />
</figure>


The figure above sketches the load shapes reported in the study [1], which are based on measurements of GPT-2 workloads. Note that this redrawing uses synthetic data to reproduce the shapes, not the original measurements. Training holds near a high plateau with occasional deep dips. Fine-tuning swings rapidly between high and low power, with the swings becoming less frequent over time. Inference shows short, sharp spikes driven by unpredictable user requests, plus a daily cycle that follows when people are awake and working.

## Grid Challenge One: Long-Term Planning and Interconnection

Over years to decades, the central problem is simple: demand is arriving faster than generation and transmission can be built. Major grid upgrades typically take 5 to 10 years to plan, permit and construct, while a data center can be built in two. Studies cited in the paper found that resource adequacy could severely limit planned data center growth in grids such as EirGrid in Ireland and Dominion Energy in the United States.

The study points to three responses. The first is **co-planning**: siting data centers, transmission lines, generation, and storage together rather than separately. The second is **co-location with dedicated generation**, for example Amazon's arrangement to take about 960 MW directly from a nuclear plant in Pennsylvania, or Google's agreement with Kairos Power for up to 500 MW of small modular reactors. The third is clearer **interconnection rules**; Texas Senate Bill 6 (2025), for instance, now requires loads above 75 MW to disclose backup generation, pay a minimum USD 100,000 study fee, prove site control, and commit to covering transmission costs.

## Grid Challenge Two: Short-Term Operation and Electricity Markets

Over hours to weeks, the grid has to schedule generation and keep reserves ready for surprises. AI loads make this harder because they are large and difficult to forecast, so operators must hold more spinning and non-spinning reserve, which costs money.

Markets feel the pressure too. In the PJM market in the eastern United States, capacity prices for the 2026 to 2027 delivery year rose to USD 329.17 per MW-day, more than ten times the USD 28.92 of the 2024 to 2025 year, with data center growth named as a major contributor. Large AI loads also push expensive peaking plants into the merit order and can cause sharp local price spikes in congested areas.

## Grid Challenge Three: Real-Time Dynamics and Stability

At timescales from fractions of a second to minutes, the problems become physical.

**Ride-through.** The converters inside AI data centers are sensitive to brief voltage dips and frequency deviations. Without adequate fault ride-through capability, a data center may disconnect itself to protect its equipment during a grid disturbance. If many facilities in one region do this at once, the sudden loss of load can make the original problem much worse. In 2024, a protection failure in Virginia's Data Center Alley caused 60 of more than 200 data centers to drop off the grid and switch to on-site generators at the same moment.

<figure align="center">
<img src="figures/fig05_frequency_trip.png" alt="Illustrative grid frequency response to sudden loss of large electronic loads" width="800" />
</figure>

The figure above sketches the ERCOT results discussed in the study [1] (redrawn for illustration, not the original data). When more than about 2,600 MW of such load trips suddenly, system frequency can rise to around 60.4 Hz, a level at which conventional generators may fail to ride through, risking cascading failures. ERCOT has since considered ride-through requirements for large data center and crypto-mining loads.

**Power swings.** When tens of thousands of GPUs alternate between computing and communicating in lockstep, the whole facility can swing by tens to hundreds of megawatts within a second. Such swings can disturb frequency, cause voltage excursions, and excite oscillations; a major resonance event was recorded across several Facebook data centers in 2017. The paper lists three mitigation approaches from the data center side: software that injects filler workloads to smooth transitions, GPU firmware that enforces ramp limits and power floors, and rack-level energy storage that absorbs and releases power as needed.

**Power quality.** Thousands of switching power supplies inject harmonic distortion. A 2024 Bloomberg analysis of sensor data from more than 700,000 homes found a strong link between proximity to data centers and degraded power quality, with effects visible within 20 miles of major clusters.

## Other Challenges: Cybersecurity, Carbon and Water

Because AI workloads are programmable, a cyber intrusion that manipulates job scheduling or UPS switching could deliberately produce sudden swings of hundreds of megawatts, or even oscillations timed to match the grid's natural modes.

On carbon, the IEA estimates that data center electricity use produced about 180 million tonnes of CO2 in 2024, possibly rising to 300 million tonnes by 2035. Almost all of this is indirect, so it depends on how clean the supplying grid is.

Water is the quiet constraint. A 100 MW U.S. data center uses about 2 million liters of water per day on average, roughly the daily use of 6,500 households. Global data center water use is around 560 billion liters a year and could reach 1,200 billion liters by 2030. Nearly two-thirds of U.S. data centers built since 2022 sit in high water-stress regions.

## Solutions From Three Sides

The study organizes solutions by who can act.

**The power grid** can improve AI load forecasting using job queue data and machine learning, build detailed electromagnetic transient (EMT) models of data center dynamics, design demand response programs suited to AI loads, and set clear standards. Simple price signals may not work, because AI operators earn far more from computing than they would save by shifting load, and price-driven deferral can cause rebound peaks. Contract-based programs work better; Google has signed agreements with utilities in Indiana and Tennessee to curtail AI workloads during grid stress. Proposed UPS ride-through specifications would require data centers to stay connected down to 50 to 70% of nominal voltage and resynchronize within one second, and NERC has set up a Large Loads Task Force.

**The data center** can exploit temporal flexibility (running training and batch inference off-peak) and spatial flexibility (sending work to regions with cleaner or cheaper power). Studies show temporal shifting can cut operating costs by up to 12% and carbon emissions by about 10%. Hardware and software matter too: under-clocking one NVIDIA A100 GPU for a particular application cut power by 40% while slowing performance by only 22%, and TinyBERT uses over 90% less energy than full-size BERT. Smarter cooling helps as well; machine-learning cooling control has delivered 9 to 21% energy savings in live deployments.

**AI users** have a role too. Choosing an appropriately sized model and writing concise prompts reduces energy per query, as the per-query figures above make clear. The authors also propose **AI demand response (AI-DR)**: offering users lower prices or other incentives to let non-urgent requests wait until the grid is less stressed, much as electricity demand response already works for homes and industry.

## The Pakistan Picture: A Grid With Spare Capacity and Few Customers

How does all of this apply to Pakistan? Pakistan's situation is almost the reverse of Virginia's or Ireland's. The problem there is not a shortage of generating capacity but a surplus of it, paid for whether or not it is used, alongside falling demand for grid electricity.

### Installed capacity and generation

According to NEPRA's State of the Industry Report 2025, Pakistan's utility-scale installed capacity stood at 41,121 MW on 30 June 2025, down from 45,888 MW a year earlier after the retirement or decommissioning of inefficient plants. (The Pakistan Economic Survey uses a broader definition that includes net-metered solar and reports 49,651 MW as of March 2026.)

<figure align="center">
<img src="figures/fig08_pk_capacity.png" alt="Pakistan installed generation capacity by source, FY25" width="800" />
</figure>

**Table 4. Pakistan utility-scale installed capacity by source, FY25 (NEPRA via Renewables First)**

| Source | Capacity (GW) | Share |
|---|---|---|
| Hydel | 11.5 | 28% |
| RLNG | 7.6 | 19% |
| Coal (local and imported) | 7.3 | 18% |
| Natural gas | 4.5 | 11% |
| Nuclear | 3.6 | 9% |
| RFO (furnace oil) | 3.3 | 8% |
| Wind | 1.8 | 4% |
| Solar | 0.8 | 2% |
| Small power producers | 0.3 | 1% |
| **Total** | **41.1** | **100%** |

Utility-scale generation in FY25 was about 135 TWh. Hydel was the largest single source at 40.0 TWh, followed by RLNG at 28.7 TWh and nuclear at 22.5 TWh. Roughly half of the electricity came from low-carbon sources (hydel, nuclear, wind, solar and bagasse), which matters for any data center that cares about its carbon footprint.

<figure align="center">
<img src="figures/fig09_pk_generation.png" alt="Pakistan utility-scale electricity generation by source, FY25" width="800" />
</figure>


### Who uses the electricity

According to the Pakistan Economic Survey 2025-26, total electricity consumption in FY25 was 113,140 GWh. Households took just over half.

<figure align="center">
<img src="figures/fig10_pk_consumption.png" alt="Pakistan electricity consumption by sector, FY25" width="800" />
</figure>

**Table 5. Pakistan electricity consumption by sector, FY25 (Pakistan Economic Survey 2025-26)**

| Sector | Consumption (GWh) | Share |
|---|---|---|
| Household | 57,455 | 50.8% |
| Industry | 29,181 | 25.8% |
| Others | 10,901 | 9.6% |
| Commercial | 9,721 | 8.6% |
| Agriculture | 5,882 | 5.2% |
| **Total** | **113,140** | **100%** |

### Idle plants and a shrinking grid customer base

The defining feature of Pakistan's grid today is underused capacity. NEPRA reports that thermal plants ran at about 43% utilization in FY25. Because power purchase contracts are largely "take-or-pay," the state pays capacity charges whether or not the plants generate. Capacity payments averaged Rs 14.21 per kWh in FY25, the largest single component of the tariff, and made up about 61% of the Rs 2.9 trillion power purchase bill.

At the same time, people are leaving the grid. Grid electricity sales fell from 125 TWh in FY22 to 111 TWh in FY25, even as the number of consumers grew 5.3% in FY25 alone. Renewables First estimates that distributed solar capacity reached about 38 GW by mid-2025 and generated roughly 51 TWh in FY25, equivalent to 46% of grid sales. Net-metered capacity alone grew from 0.7 GW in FY22 to 6.8 GW in FY25.

<figure align="center">
<img src="figures/fig11_pk_grid_vs_solar.png" alt="Pakistan grid sales versus net-metered solar capacity" width="800" />
</figure>

When fixed costs are spread over fewer units, the price per unit rises, which pushes even more customers toward solar. This is the spiral the government hopes large new loads such as data centers can help break.

### The 2,000 MW allocation

In May 2025 the Ministry of Finance announced that 2,000 MW of electricity would be allocated in a first phase to bitcoin mining and AI data centers, describing it as a way to turn underused generation into a "high-value digital asset." The Power Minister said the country had about 7,000 MW of surplus capacity and wanted to sell it to new sectors such as data centers at a marginal cost of about Rs 24 per kWh. The plan drew criticism from those who pointed to summer load-shedding and high household tariffs.

<figure align="center">
<img src="figures/fig12_pk_allocation_context.png" alt="The 2,000 MW allocation compared with Pakistan's installed capacity, peak demand and surplus" width="800" />
</figure>

The numbers help put this in proportion. On the power side, 2,000 MW is about 5% of utility-scale installed capacity and about 7% of the roughly 28 GW summer peak in recent years. It is equal to about twenty hyperscale AI facilities at the 100 MW scale described in the study. On the energy side, a 2,000 MW load running at a 90% load factor would use about 15.8 TWh a year. That is around 14% of FY25 grid sales, more than the entire commercial sector (9.7 TWh) and almost three times agriculture (5.9 TWh). (This energy figure is my own back-of-the-envelope calculation, not an official estimate.)

That is large enough to make a real difference to how much of the fixed capacity bill gets paid by grid sales. It is also large enough to bring every challenge in the study home.

## Applying the Study's Lessons to Pakistan

**Long-term planning: the binding constraint is transmission, not generation.** Pakistan has spare generating capacity, but its grid does not move power well. In FY25, 64% of 500 kV transformers and 59% of 220 kV transformers ran above 80% of their capacity, and the south-to-north corridor is limited to about 1,800 MW in places because of infrastructure constraints. The Matiari-Lahore HVDC line ran at only 35% utilization because downstream substations were delayed. A cluster of data centers placed without regard to these bottlenecks would just move the congestion around. The study's call for co-planning applies directly: data centers should be sited where surplus power can actually reach them, for example near underused coal and RLNG plants or close to the nuclear plants near Karachi, and planned together with the grid upgrades already scheduled.

**Short-term operation: AI load could help, if it is flexible.** Pakistan's peak demand runs in summer evenings, when solar output collapses and air conditioners run hardest. A data center that draws steadily around the clock helps fill troughs and raise plant utilization, which is exactly what the capacity-payment problem needs. But an AI facility that adds load at the evening peak would worsen load-shedding. The study's ideas of contract-based demand response and temporal flexibility (scheduling training and batch work in the middle of the day, when rooftop solar has already cut grid demand) fit Pakistan's load shape well. Tariff design could reward exactly that behavior.

**Real-time stability: a weaker grid is more exposed.** A grid that already struggles with overloaded transformers and occasional nationwide blackouts has less margin to absorb large, fast power swings. The ERCOT experience, where losing about 2,600 MW of electronic load pushed frequency to dangerous levels, is a warning for a system whose total peak is about a tenth of ERCOT's peak. Before connecting hundreds of megawatts of AI load, Pakistan should adopt ride-through standards, ramp-rate limits, and dynamic model requirements of the kind the study describes, and should require on-site storage to smooth swings.

**Water.** Pakistan is one of the most water-stressed countries in the world. A 100 MW facility using 2 million liters a day would be hard to justify in many locations. Liquid and closed-loop cooling, and siting near the coast or in cooler northern areas, should be preconditions rather than afterthoughts.

**Carbon.** About half of Pakistan's utility-scale generation is low-carbon. If AI load is served mainly from idle imported coal and RLNG plants, its carbon footprint will be high and its fuel import bill significant. If it is matched with hydel, nuclear, and new solar and wind, Pakistan could offer genuinely clean compute, which international customers increasingly demand.

**Table 6. The study's challenges mapped onto Pakistan's grid**

| Challenge identified in [1] | Pakistan's situation | Possible response |
|---|---|---|
| Generation shortage | Surplus: about 7 GW idle, thermal utilization 43% | Use AI load to raise utilization of existing plants |
| Grid infrastructure limits | Overloaded 500/220 kV transformers; south-north corridor constraints | Co-plan data center sites with transmission upgrades |
| Interconnection policy and tariffs | Ad hoc 2,000 MW allocation; tariff at marginal cost debated | Clear interconnection rules, study fees and flexibility-linked tariffs |
| Dispatch and reserves | Evening summer peak; solar-driven midday trough | Contract-based demand response; daytime scheduling |
| Ride-through and power swings | Grid with limited margin, history of blackouts | Ride-through standards, ramp limits, on-site storage |
| Water | High national water stress | Liquid and closed-loop cooling; careful siting |
| Decarbonization | About half of generation is low-carbon | Match AI load with hydel, nuclear and renewables |

## Conclusion

The study by Chen and colleagues [1] makes a clear point: AI data centers are not just bigger versions of the server farms we already know. They pack more power into each rack, change their draw faster, connect to the grid through electronics rather than machines, and cluster in particular places. Those features create problems at every timescale a grid operator cares about, from building transmission over a decade to holding frequency steady over a second. The solutions have to come from grid operators, data center builders, and AI users working together.

For Pakistan, this is both an opportunity and a test. The country has something the rest of the world is short of: generating capacity that is already built and already being paid for. A well-designed AI data center sector could turn that burden into revenue, lower the fixed cost each household pays, and build a domestic digital industry. But the same sector, planned badly, could congest an already strained transmission network, deepen evening shortages, consume scarce water, and expose a fragile grid to large, fast swings it is not built to absorb. The difference will come down to the details the study emphasizes: where facilities are sited, how they connect, when they run, and what standards they must meet.

## Sources

1. Xin Chen, Xiaoyang Wang, Ana Colacelli, Matt Lee, Le Xie, "Electricity Demand and Grid Impacts of AI Data Centers: Challenges and Prospects," Elsevier, 2026. Available at ScienceDirect: [https://www.sciencedirect.com/science/article/pii/S2950160126000458](https://www.sciencedirect.com/science/article/pii/S2950160126000458) (source of all global and U.S. figures, Tables 1 to 3, and the redrawn figures on AI data centers)
- NEPRA, [State of the Industry Report 2025](https://www.nepra.org.pk/publications/State%20of%20Industry%20Reports/State%20of%20Industry%20Report%202025.pdf)
- Renewables First, [Pakistan Electricity Review 2026](https://uploads.renewablesfirst.org/Pakistan%20Electricity%20Review%202026.pdf) (installed capacity, generation mix, distributed solar, grid sales, utilization and transmission data)
- Finance Division, [Pakistan Economic Survey 2025-26, Chapter 14: Energy](https://www.finance.gov.pk/survey/chapter_26/14_Energy.pdf) (FY25 sectoral consumption, 49,651 MW capacity)
- Geo News, [Discos' performance piles Rs397bn onto circular debt in FY24-25: Nepra](https://www.geo.tv/latest/645603-discos-performance-piles-rs397bn-onto-circular-debt-in-fy24-25-nepra) (41,121 MW capacity, Rs 14.21/kWh capacity price)
- Dawn, [Govt allocates 2,000MW for Bitcoin mining and AI data centres](https://www.dawn.com/news/1913238) and [follow-up report](https://www.dawn.com/news/1913342) (7,000 MW surplus, Rs 24/kWh marginal cost)
- Profit, [61% of Pakistan's Rs2.94 trillion power bill in FY25 went to capacity payments](https://profit.pakistantoday.com.pk/2026/02/27/61-of-pakistans-rs2-94-trillion-power-bill-in-fy25-went-to-capacity-payments-report/)
