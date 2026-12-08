---
title: "Everything but the radiator: cooling Rubin on AI1"
slug: ai1-cooling-chain-half-a-rubin
type: research
status: published
date: 2026-12-08
updated: 2026-12-08
tags:
  - space
  - thermal
  - orbital-data-centers
  - starmind
  - rubin
summary: Carrying SpaceX AI1's 160 m² radiator through the chip-to-panel chain gives about 1,100 W per Rubin GPU with nominal inputs and about 2,000 W with every input at its best. A Rubin GPU is 2,300 W. The panel isn't what stops it, unless NVIDIA's 45 °C coolant inlet applies in space.
verification_status: partial
verified_on:
---
SpaceX says its AI1 satellite carries up to 250 kW of compute and gets rid of the heat through a 160 m² deployable liquid radiator. NVIDIA says the first-generation Starmind satellite is "based on an optimized NVIDIA Vera Rubin NVL72 system". NVIDIA's space version of the rack, Kyber Galaxy, is 72 Rubin GPUs and 36 Vera CPUs. One Rubin GPU is rated at 2,300 W.

I got bored and it was on my list so I started building this

The radiator on its own has already been worked out by other people, and it roughly passes if you treat the panel as perfect. I wanted to know what happens when the heat first has to get from the GPU die to that panel, so I built a model of every step in between: [NIR-Labs/orbital-thermal](https://github.com/NIR-Labs/orbital-thermal), numbers from commit `1f12331`.

Short version: the radiator has room, and the path to it doesn't. What I found:

- **About 1,100 W per GPU at nominal, about 2,000 W with every input at its best.** Never the full 2,300 W.
- **The panel isn't what stops it.** At 1,132 W per GPU the panel sits around 57 °C. The 38 K lost between the die and the panel is what runs out. That flips if NVIDIA's 45 °C coolant inlet also holds in space.
- **One pad decides most of it:** the one between the GPU lid and the cold plate (TIM2). With the best ground pad, nominal goes to about 1,510 W. With the best space-rated pad in NASA's table it drops to about 910 W, and I have no idea yet whether the ground pad keeps working through years of vacuum and thermal cycling.
- **Five years of coating wear barely matters:** 0.3 to 1.6 %.
- **Three of the ICEF roadmap's numbers didn't hold up** when I checked what they cite.

## What I tested

### What AI1 claims

Every number below has a status: claimed (SpaceX, NVIDIA or a vendor says so), reported (third party) or assumed.

- **Radiator:** "DEPLOYABLE LIQUID RADIATOR 160 m²" on the [Starmind page](https://www.spacex.com/spacexsi/starmind), under the AI1 heading, Thermal tab. Claimed.
- **Load:** "COMPUTE PAYLOAD: Up to 250 kW peak / 175 kW average", same page, Overview tab. Claimed.
- **ICEF's AI1 figures are different:** ICEF uses AI1's June 2026 figures (110 m², 150 kW peak). SpaceX's page now lists 160 m² and 250 kW, and that's what I use.
- **Payload:** NVIDIA's 24 Aug release has "the first-generation Starmind AI satellite based on an optimized NVIDIA Vera Rubin NVL72 system" ([NVIDIA press release](https://investor.nvidia.com/news/press-release-details/2026/SpaceXAI-Adopts-NVIDIA-Vera-CPU-to-Accelerate-Agentic-AI-at-Massive-Scale/)). Claimed for the first generation, which is a whole generation, not one named satellite. It never mentions AI1.
- **AI1 is first-generation Starmind:** SpaceX's page doesn't say AI1 is the first, and NVIDIA's release doesn't name AI1. Assumed.
- **Kyber Galaxy:** the [NVIDIA dev blog](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents) says Kyber Galaxy, the space version, "brings 72 NVIDIA Rubin GPUs and 36 Vera CPUs together", but it never mentions SpaceX or AI1. Claimed for Kyber Galaxy, not for AI1.
- **GPUs per satellite:** 72, one Kyber Galaxy. The dev blog gives Kyber Galaxy's performance "per satellite", which points that way, but it never mentions AI1, and no source says one system is AI1's whole payload. Assumed.
- **GPU power:** 2,300 W per Rubin ([TechPowerUp](https://www.techpowerup.com/gpu-specs/rubin-gpu.c4425)). Reported.
- **Everything that isn't a GPU:** 61.4 kW. Lenovo's NVL72 guide says "Rack TDP is up to 227 kW at MaxP" ([Lenovo LP2527](https://lenovopress.lenovo.com/lp2527-lenovo-nvidia-vera-rubin-nvl72)); take away 72 × 2,300 W. That is the ground rack. NVIDIA hasn't published the space version's split. Claimed.

So in the model, radiator load = 72 × (watts per GPU) + 61.4 kW. A full rack at 2,300 W per GPU is 227 kW. SpaceX's 250 kW peak is more than that, and SpaceX lists it as compute payload, so either the space rack draws more than the ground one or AI1 carries more compute than one rack.

### From the die to the panel

NVIDIA describes the shape: liquid loops carry heat from cold plates on every compute and switch blade to the satellite's radiators ([NVIDIA dev blog](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents)). I split that into one temperature drop per step and gave every step a sourced range:

- **TIM1**, die to lid: 2 to 15 mm²·K/W ([Arieca](https://arieca.com/ext-product-portfolio))
- **TIM2**, lid to cold plate: 0.04 K·cm²/W for the best ground pad ([PTM7950](https://prod-edam.solstice.com/content/dam/honeywell-edam/pmt/oneam/en-us/electronic-materials/thermal-interface-materials/documents/100600-esm-tds-ptm7950-pcm-ltr-en.pdf)) up to 1.84 for the best space-rated pad in NASA's table ([NASA SOA, Table 7-7](https://www.nasa.gov/wp-content/uploads/2026/05/7-soa-thermal-2026-final.pdf))
- **Cold plate:** 0.006 to 0.035 K/W across catalogue plates ([QATS](https://www.qats.com/Products/Liquid-Cooling/AI-Chip-Coolers)), 0.013 measured on a GB300 plate ([ToneCooling](https://tonecooling.com/nvidia-gb300-nvl72-liquid-cold-plate))
- **Coolant rise:** 7.5 to 12 K, 10 K typical ([OCP](https://www.opencompute.org/documents/oai-system-liquid-cooling-guidelines-in-ocp-template-mar-3-2023-update-pdf/), p.7)
- **Loop to panel joint:** 7,000 to 15,000 W/m²·K ([ICES-2016-20](https://ttu-ir.tdl.org/server/api/core/bitstreams/0c3c8fef-9dfc-4778-a2be-58d50cbbf702/content))
- **Fin efficiency:** 0.75 to 0.9 ([Iwata 2021](https://arc.aiaa.org/doi/full/10.2514/1.A35030), [TFAWS](https://tfaws.nasa.gov/wp-content/uploads/TFAWS19-AT-14.pdf))

### The cases

- **best / worst:** every range at its good or bad end
- **nominal:** every range at its midpoint, except three that have a better-supported value: cold plate at the 0.013 K/W measured on the GB300 plate (the midpoint would be 0.0205), coolant rise at the 10 K OCP calls typical, and fin efficiency at its 0.9 design target
- **near-worst:** every range 75 % of the way from best to worst
- **dry bolted joint:** a bare metal loop-to-panel joint at 250 W/m²·K ([NASA guidebook](https://ntrs.nasa.gov/api/citations/20230013900/downloads/NASA%20Thermal%20Control%20Engineering%20Guidebook%20v4.pdf)), the rest nominal

The chip limit is 95 °C. NVIDIA doesn't publish a maximum chip temperature for Rubin. The 95 comes from [Frore via Tom's Hardware](https://www.tomshardware.com/pc-components/liquid-cooling/frore-claims-its-liquidjet-can-drop-nvidia-rubin-gpu-temperatures-by-10-c-can-also-boost-performance-by-15-percent-as-hyperscalers-eye-using-delidded-gpus-in-production-environments), so it's assumed. I also ran 85 °C, because ICEF says high-performance chips run "near 85–95 °C".

## How much power can each GPU draw?

About 1,100 W at nominal and about 2,000 W at best before the chip reaches 95 °C. Rubin is rated at 2,300 W.

I started at full power. Here is where the heat goes at 2,300 W per GPU (227 kW), at nominal:

```
panel root                    92.53 °C
+ loop -> panel joint          1.29 K
- half the coolant rise        5.00 K   cold plates get the coldest coolant
+ cold plate                  29.90 K
+ TIM2, lid -> cold plate     43.24 K
+ TIM1, die -> lid            13.43 K
= chip                       175.39 °C
```

The panel is just under 95. The chip is 80 °C over its limit. With every input at its best end the chip-to-panel drop shrinks to 13 K and the chip lands at 106 °C, still over. At its worst end the drop is 189 K.

Holding the chip at 95 °C with Rubin at full power would take a 183 m² panel in the best case and 505 m² at nominal. In the worst case no panel size is enough.

So I flipped the question: with the 160 m² panel, how many watts can each GPU draw before the chip reaches the limit?

| case | chip ≤ 95 °C | chip ≤ 85 °C |
|---|---|---|
| best | 1,994 W | 1,729 W |
| nominal | 1,132 W | 998 W |
| near-worst | 732 W | 639 W |
| worst | 583 W | 507 W |
| dry bolted joint | 761 W | 659 W |

![Max watts per GPU for each case](attachments/2026-12-08-w-per-gpu-sweep.png)

**Chip temperature against power per GPU, with the 160 m² panel.** Each dot is where a case reaches 95 °C or 85 °C. The shaded band runs from every input at its best end to every input at its worst. Every dot sits left of Rubin's 2,300 W line.

The best case reaches 87 % of Rubin's 2,300 W. Nominal is about half. For scale, SpaceX's own 175 kW average works out to about 1,580 W per GPU, which needs inputs well above nominal.

## Is the radiator the bottleneck?

Not at the power the chain allows. At the 250 kW peak the panel alone would fail too, and if NVIDIA's 45 °C coolant inlet holds in space, the radiator becomes the limit.

The panel is held knife-edge to the Sun, "leaving both of its faces free to radiate to deep space" ([ICEF cooling chapter](https://icef.go.jp/wp-content/themes/icef_new/pdf/roadmap/2026/ICEF%20SBDC%20Roadmap%20Ch1.3%20Cooling%20Nov%202026.pdf)). So 160 m² of panel radiates from 320 m².

```
q_in = ε · 240 · F + α · 1361 · 0.30 · F        absorbed Earth IR + reflected sunlight, W/m²
Q + q_in · A · 2 = ε · σ · A · 2 · T⁴            radiator balance
```

With ε 0.85, α 0.15 and an Earth view factor F of 0.25, a perfect panel (fin efficiency 1) has to run at:

- 175 kW: 63 °C
- 210 kW: 77 °C
- 250 kW: 91 °C

That matches what others got for the radiator step: about 79 °C at 250 kW with no Earth in view, about 90 °C with Earth's infrared added ([Medium](https://medium.com/@asish_kumar/nvidia-and-spacex-want-72-gpus-in-orbit-by-2027-each-satellite-will-be-wider-than-a-747-1f326f59ec64)), and a [Space Stack Exchange answer](https://space.stackexchange.com/questions/70821/can-the-deployable-liquid-radiator-system-measuring-160-square-meters-in-a-starm) whose short answer is "Not impossible, but also not so simple."

I first wrote "all under 95 °C" here and that was wrong for my own model. A real panel cools away from the coolant tubes, and I use a fin efficiency of 0.9 everywhere else. With that the panel runs at 72, 86 and 101 °C. At the 250 kW peak the panel alone is already over 95. It would need a fin efficiency of at least 0.96 to stay under.

The bigger catch is that 95 °C is the chip limit, not the panel limit. The panel has to be colder than the chip by however much the cooling chain loses on the way. At the nominal answer of 1,132 W per GPU the panel sits around 57 °C, and the chain eats the other 38 K. The chain runs out first.

Unless the coolant inlet is capped. NVIDIA's [NVL72 spec table](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) lists "Inlet Temp 45°C", without saying whether that's a maximum or a nominal. My model doesn't cap it, and at 1,132 W the cold plates get about 52 °C coolant. If 45 °C is a hard ceiling, max drops to about 936 W per GPU at nominal (about 971 W at best), and the radiator becomes the limit with the chip only at 80 °C. That's the ground-rack spec and may not apply to a loop built for space, but it would flip this answer.

## What decides the answer?

Mostly TIM2, then the cold plate.

I swung each input across its range with everything else at nominal and watched the nominal 1,132 W. Each number is the biggest move up or down:

- TIM2: 33 % (914 to 1,508 W across its range)
- cold plate: 22 %
- lid contact area (25 to 100 cm², half to double my guess): 20 %
- fin efficiency: 18 %
- chip limit (±10 %): 11 %
- emissivity, panel area, two faces (±10 %): about 9 % each
- TIM1: 6 %
- GPU count (±10 %): 5 %
- everything else: under 4 %

The lid contact area isn't sourced, so I swung it from half to double instead of ±10 %. At ±10 % it moves the answer under 3 % and would hide in "everything else".

TIM2 is most of the story. With the best ground pad (PTM7950), nominal goes to about 1,510 W and best stays at 1,994 W. With the best space-rated pad in NASA's table (CV-2946), nominal drops to about 910 W, and even with everything else at its best it stops at about 1,060 W.

![TIM2 sweep at the three Starmind load cases](attachments/2026-12-08-tim2-sweep.png)

**Chip temperature and needed panel area across the TIM2 range, at SpaceX's three load cases.** Top: chip temperature with the 160 m² panel. Bottom: panel area to hold the chip at 95 °C, log scale. Thick line nominal, dashed near-worst, band best to worst. Even at the 175 kW average, only the best case with TIM2 under about 0.55 K·cm²/W stays under 95 °C. Nominal misses even with the best ground pad (about 99 °C).

So AI1 only gets close to Rubin's rated power if ground-grade interface material keeps working in vacuum, through thermal cycling, for years. NASA's table covers pads for smallsat electronics, not 2,300 W on a GPU lid.

Two things about that 33 % that I can't separate from the pad itself. The TIM2 drop scales with the lid contact area, which I assumed at 50 cm², as much as it scales with the pad. And TIM2's range spans 46×, so its linear midpoint (0.94 K·cm²/W) sits near the bad end. The geometric midpoint (0.27) would put nominal at about 1,390 W.

## Does five years of coating wear change it?

Barely: 0.3 to 1.6 %.

Radiator coatings darken in orbit: UV and atomic oxygen raise the solar absorptivity α. I aged the coating with measured low-orbit data:

- **clean:** AZ-93, a white radiator paint, after 3.956 years outside the ISS: α rose by 0.001 to 0.003 ([NASA/TM-2008-215173](https://ntrs.nasa.gov/api/citations/20080018585/downloads/20080018585.pdf), Table 4)
- **contaminated:** the same paint family with silicone contamination: "solar absorptance increased from 0.16 to 0.23" in 18 months ([Finckenor, MISSE](https://ntrs.nasa.gov/api/citations/20080031037/downloads/20080031037.pdf))
- **emittance:** 0.906 to 0.904 after 237 days on Mir; the 4-year ISS samples showed "no measurable change in optical properties"

Nominal goes from 1,132 W to 1,129 W (clean) and 1,114 W (contaminated). Best goes from 1,994 W to 1,988 W and 1,965 W.

It's small because the panel never faces the Sun. α only touches the sunlight Earth reflects onto it. That changes if the satellite has to turn, for example to dodge debris, and that case isn't in the model.

## Do the ICEF roadmap's numbers hold up?

Three of them don't.

The [ICEF roadmap's cooling chapter](https://icef.go.jp/wp-content/themes/icef_new/pdf/roadmap/2026/ICEF%20SBDC%20Roadmap%20Ch1.3%20Cooling%20Nov%202026.pdf) is the best single source on this, and I used it a lot. These three didn't survive a check:

1. **An 8 K drop from chip to radiator.** The text cites a [LiteBIRD readout paper](https://arxiv.org/abs/2207.11374), where an FPGA's path to the spacecraft radiator loses about 10 °C (7 simulated, 14 measured in vacuum). That's a ~43 W box cooled through a few centimetres of metal, with no fluid loop. Here the same drop is 13 K at best, 83 K at nominal and 189 K at worst, at 2,300 W.
2. **An Earth view under a tenth.** ICEF says a knife-edge panel "sees little of Earth (less than a tenth of its field of view)". For a panel standing edge-on to Earth in Starmind's sun-synchronous shell, 565 to 585 km ([FCC DA 26-1273](https://docs.fcc.gov/public/attachments/DA-26-1273A1.pdf)), the view factor from [Howell's catalogue, B-42](https://thermalradiation.net/sectionb/B-42.html) is 0.252 to 0.255. For a panel that radiates from both faces, at least one face always sees a quarter of Earth or more at that height. ICEF says the same thing later in the chapter: "each face of a deployed panel still sees a large fraction of Earth's disk".
3. **+40 % radiator area after five years.** This comes from an [IEEE Spectrum piece](https://spectrum.ieee.org/orbital-data-centers-heat) by an ABI Research analyst. His back-of-the-envelope model has the emissivity falling, which the flight data above doesn't show, and he doesn't give the emissivity values behind it. ICEF itself says the estimate is "based on studies of conventional spacecraft, not from SBDCs". Applied as a 160/1.4 m² panel it would cut nominal to 812 W, against 1,114 W in the contaminated case above.

## What this doesn't prove

- **Direct sun on the faces:** zero while the panel is held edge-on. NVIDIA says customers "generally position the radiator panels to sit edge-on to the Sun". Not while turning.
- **Eclipse, cold cases, a sink temperature above deep space:** not modelled.
- **The 95 °C limit:** assumed, not an NVIDIA number.
- **Lid contact area, 50 cm²:** assumed. It scales the TIM2 drop as much as TIM2 itself does.
- **AI1 is first-generation Starmind:** assumed. SpaceX shows AI1 on its Starmind page, NVIDIA describes the first generation, and neither links the two.
- **GPUs per satellite:** 72 is Kyber Galaxy's count, and Kyber Galaxy is NVIDIA's space version. That one Kyber Galaxy is AI1's whole payload is my assumption. The dev blog gives its performance "per satellite", which points that way, but it never mentions AI1.
- **Non-GPU heat:** taken from the ground rack. NVIDIA hasn't published the space version's split.
- **Coolant inlet temperature:** not capped in the model. See the 45 °C note in the radiator section.
- **Joint values:** measured on equipment-side interfaces and used as a proxy for the coolant-to-panel joint. Across their range they move the answer by under 1 %. A bare metal joint is the separate dry-joint case.

## What this means

- The radiator area is the number everyone quotes, and it's the easy part. The interfaces between the die and the coolant decide the answer.
- A roadmap's assumption is only as good as what it cites. Two of ICEF's three came from hardware nothing like a 2,300 W GPU.
- The ground rack is the best public proxy for the space one. That has to be said every time it's used.

## Open questions

- Does a ground-grade TIM2 like PTM7950 survive years of vacuum and thermal cycling at GPU power? That's the single biggest unknown.
- Is NVIDIA's 45 °C inlet a ceiling, and does it carry over to the space loop? If yes, the radiator is the limit after all.
- What's the real lid contact area? Everything TIM2 says is scaled by it.
- What happens while the satellite turns and the faces see the Sun?

## How I measured it

The model is [NIR-Labs/orbital-thermal](https://github.com/NIR-Labs/orbital-thermal), about 560 lines of Python. Every input lives in `inputs.toml` with a value, unit, status (claimed / reported / assumed), source link and note. `w_sweep` solves the max watts per GPU by bisection, `system` prints the stack above, `tim2_sweep` draws the TIM2 chart, and 11 tests check the cases stay ordered and the solver lands on the limit.

Numbers in this post come from commit `1f12331`. The fin-efficiency panel temperatures, the 45 °C inlet numbers and the sensitivity list come from quick scripts against the same functions, not committed ones.

Full input table with sources: [README, Inputs](https://github.com/NIR-Labs/orbital-thermal#inputs).
