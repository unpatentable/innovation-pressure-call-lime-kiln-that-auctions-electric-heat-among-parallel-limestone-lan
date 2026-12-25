# Pressure-Call Lime Kiln That Auctions Electric Heat Among Parallel Limestone Lanes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Carbon Capture & Utilization](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=carbon-capture-utilization)

---

### Why We Invented This Technology
Docket: open problem #12305 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
An all-electric kiln calcines limestone in parallel, indirectly heated lanes that share one pure-CO2 header. Every few minutes the header pressure drops by about 5%. This single "call" lowers the decomposition temperature in every lane at once. Bed still holding carbonate releases a CO2 pulse, while finished lime stays almost silent. Each pulse's height and decay reveal that lane's reaction conductance and remaining calcining inventory. These become physically measured bids for electricity. A uniform-price auction then allocates heater power, and its demand curve can be offered to the power market. The aim is fossil-free lime with concentrated CO2 at about 1.1 MWh/t CaO (estimate), produced mainly in low-price hours, for air capture, mineralization, ocean alkalinity and cement.

## Background & Prior Work
Leilac's indirectly heated calciner keeps process CO2 separate, and SaltX uses electric plasma calcination. [Electrified drop-tube modelling](https://ecp.ep.liu.se/index.php/sims/article/download/356/314/257) divides feed among tubes. [US4748010A](https://patents.google.com/patent/US4748010A/en) uses vacuum so that retained heat finishes partly calcined stone. [Leilac's 2025 flexibility paper](https://www.leilac.com/wp-content/uploads/2025/06/expanding-cements-energy-flexibility-ieee-pca-conference-paper-2025.pdf) shifts between fuel and electricity.

Auction control of heat is also established. [US 6,834,811](https://uspto.report/patent/grant/6,834,811) has agents compete for thermal resources, and [US8639392B2](https://patents.google.com/patent/US8639392B2/en) bids from temperature error.

Temperature is a poor bid in a kiln because calcining stone is held near its equilibrium temperature whether much or little carbonate remains. Here the bid comes from a shared pressure disturbance and each lane's time-resolved CO2 response. Pressure is the diagnostic, not the main driver of calcination.

## Competitive Landscape & Strategic Edge
Leilac and SaltX compete on how heat enters the stone. Conventional shaft-kiln suppliers compete on heat recovery. This design targets a different loss: electricity delivered to lanes that can no longer turn it into lime efficiently. Uniform control overheats fast lanes and underheats slow ones, and operators usually learn of this from delayed product samples. The blind spot is that equilibrium calcination contains its own fast sensor, because a small pressure change moves the reaction temperature everywhere at once. One header valve therefore interrogates every lane without probes in the hot bed. The method could also be licensed or retrofitted to other indirectly heated calciners that have separate gas metering, making it complementary to incumbents.

## Core Concept
**Kiln layout.** Each lane is a vertical slot 30 mm thick, 300 mm wide and 550 mm tall in its hot zone, with FeCrAl alloy walls heated on both faces. Limestone of 3–8 mm descends as a moving bed. The bench hot zone holds about 7 kg, with roughly 50 minutes' residence. Baseline header pressure is 1.08 bar absolute, so the kiln never draws in air. Product CO2 rises through incoming stone and preheats it. Lime leaves through a particle-filled seal leg into a separate closed loop of dry, CO2-free air. That loop passes lime heat to the stone preheater through metal walls. Keeping CO2 out of the cooler prevents hot lime from recarbonating. A metered dry-air bleed (0.5–1% of CO2 flow) protects the seal and is subtracted from flow readings.

**The pressure call.** Calcite equilibrium is approximately P_eq(atm) = 4.137×10⁷ exp(−20,474/T). At 1.08 bar, T_eq is about 899 °C and dP_eq/dT is about 0.016 bar/K. Every 10 minutes, with heater power frozen:

1. Record each lane's CO2 flow for 60 s as a baseline.
2. Lower header pressure by 50 mbar within 2 s and hold for 75 s. T_eq falls about 3.1 K.
3. Restore the pressure and record the mirror response. Averaging both edges cancels slow drift.
4. Discard the first 3 s and subtract the gas-expansion signal measured with inert stone.

This borrows the pump–probe logic of ultrafast science: a sharp common disturbance, then time-gated observation. No laser is needed.

**Reading the bids.** Each lane is fitted with Δn(t) = J·exp(−t/τ) + B, where B absorbs drift. Reaction conductance is G = J/ΔP. With P′ = dP_eq/dT, wall-to-reaction conductance U and reaction enthalpy ΔH ≈ 168 kJ/mol, the heat capacity still held on the calcining plateau is:

C = τ(U + ΔH·G·P′)

U equals decarbonation heat flow divided by (T_wall − T_reaction), where T_reaction = T_eq(P) + n/(G·P′). The pinned fraction is c = C/C_full. C_full is calibrated at start-up, when the whole hot zone is calcining. Residual-CO2 samples correct for the changing heat capacity of stone and lime.

For a 4.9 kW lane making 4.8 kg/h CaO, steady CO2 flow is about 0.024 mol/s. Assuming 10 K reaction superheat and C ≈ 6.8 kJ/K, the calculated jump is about 31%, τ is about 16 s and the released pulse is about 0.12 mol. Gas expansion contributes only about 0.006 mol. A finished lane gives essentially that expansion signal alone, so the two states are distinguishable.

**Clearing the auction.** Lane i's marginal bid for power q, in $/kWh, is:

b_i(q) = V·c_i − [κ_w + κ_b(1−c_i)]·exp[β(T_eq + R_i·q − T_ref)]

V is the lime margin per kWh before electricity, κ_w prices heater wear, κ_b prices overburning, and R_i = (T_wall − T_eq)/q_i is measured. Bids fall monotonically with q, so demand at price λ has a closed form:

q_i(λ) = {T_ref − T_eq + (1/β)·ln[(V·c_i − λ)/(κ_w + κ_b(1−c_i))]}/R_i

Power is clipped so that T_wall stays at or below 1,050 °C. If V·c_i ≤ λ, the lane moves to hot hold. The controller first sets λ to the grid price. If total demand exceeds the site limit, bisection raises λ until demand equals supply. Every running, unclipped lane then has the same marginal value of heat. Power changes are limited to 10% per minute.

*Illustration with assumed values:* V = 0.085, κ_w = 0.005 and κ_b = 0.04 $/kWh, β = 0.03/K, T_ref = 1,000 °C and R = 25 K/kW. At λ = 0.03, a lane with c = 0.85 receives 5.8 kW, while one with c = 0.60 receives 4.0 kW. At λ = 0.045 they receive 5.3 and 2.4 kW. Equal-temperature control would give both lanes the same power and overburn the second.

**Feed and grid coupling.** Feeder speed follows m_i = (q_i/e)[1 + 0.5(0.80 − c_i)], where e is lane energy use per kilogram of stone. A long calcining plateau slows discharge, and a short one speeds it. The finished final fifth of the lane is the conversion safety margin. The summed curve D(λ) = Σq_i(λ) is also the plant's price-sensitive demand bid where market rules allow, or its internal response to a posted tariff. Fixed small heaters cover shell losses during hold.

**Optional embodiment.** During short holds, stored CO2 can be returned so that slight recarbonation supplies heat and pins the lane near T_eq. This can plug pores and requires recalcination, so it is not the primary mode.

## Physics & Logical Feasibility
The auction cannot reduce reaction enthalpy. From ambient limestone, calcination needs about 178 kJ/mol, or 3.18 GJ/t CaO. The hot products carry about 87 kJ/mol. Recovering 85% and allowing about 14 kJ/mol for shell loss gives roughly 205 kJ/mol, or 1.02 MWh/t. Auxiliaries bring the estimate to 1.1 MWh/t. This should beat typical rotary kilns and many capture-equipped systems, but not the reaction floor or necessarily the best uncaptured shaft kiln.

The probe requires near-equilibrium calcination, particles small enough to respond within the 75 s window, and superheat above the 3.1 K shift so the return step does not cause recarbonation. Dolomite can yield mixed CaO·MgO, because its calcite stage gives the same signal. Pure magnesite normally decomposes far from equilibrium, so it needs heater-power calls instead, a weaker version of the method.

## Implementation Readiness & Key Constraints
The proposed bench rig has three lanes, about 15 kW of heating and about 14 kg/h of CaO. An estimated materials budget is:

- Lanes and heaters: $13,000
- Flow meters and valves: $8,000
- Controls: $5,000
- Recuperators and blowers: $7,000
- Feeders, frame and insulation: $6,000
- Analysis: $4,000
- Contingency: $5,000

The total is $48,000, assuming donated labour and an existing ventilated laboratory with adequate power. It funds proof of the mechanism, not a commercial kiln.

Work proceeds through four gates: inert-stone calibration; a single-lane pressure call; three-lane clearing with deliberately mismatched stone; and a 200-hour run following recorded electricity prices. Pass criteria are c within ±0.08 of sampled values, at least 95% conversion, and at least 98% dry CO2. The main dependencies are reliable seals, steady solids flow and fast metering downstream of cooling.

## Utility & Purpose
Lime production releases about 0.785 t of process CO2 per tonne of CaO, plus fuel emissions. This kiln removes on-site combustion and delivers process CO2 in concentrated form. The product is CO2-free only if that gas is durably stored and the electricity is low-carbon. Direct beneficiaries are lime producers, mineral-looping air-capture developers, ocean-alkalinity projects and cement makers. Looping operators gain most, since they recalcine the same material repeatedly and lose performance when it sinters. Limiting time at high temperature should help preserve reactive lime, though this needs cycling tests. Small plants could begin with a few lanes beside an existing quarry, crusher and lime-handling system.

## Potential Applications & Impact
The first use is a slipstream unit at an operating lime plant. Later units could regenerate carbonate from air capture, calcine pulp-mill lime mud after pelletizing, or supply low-carbon lime to cement and steel. Scale-up keeps the 30 mm slot thickness, because it sets heat-transfer distance and response time. Capacity grows by widening panels and adding lanes.

More broadly, the pressure call offers a general instrument for reversible gas–solid reactors operating near equilibrium. Hydroxide dehydration, metal-hydride storage and sorbent regeneration could use the same shared disturbance and private response. If successful, kilns would become measurable, price-responsive loads. That could absorb surplus renewable power while making lime inventory a low-cost buffer between variable electricity and steady carbon-removal demand.

## Market/Adoption Feasibility (If Applicable)
At $30/MWh, electricity costs about $33/t CaO. Adding assumed stone ($22), operations ($15) and capital ($25) gives about $95/t before CO2 transport and storage. These are scoping estimates, not quotations. The kiln is most competitive against gas kilns that must also capture CO2; undercutting uncaptured gas firing would generally need very cheap power or a carbon value. One [lime-sector study](https://orbi.uliege.be/bitstream/2268/348969/1/Mitraki%20et%20al__manuscript%20lime.pdf) puts the competitive ceiling for low-carbon power near €62/MWh. Running fewer hours lowers power cost but raises capital cost per tonne, so bids should include that trade-off. Existing quarries, product standards and electricity-market rules remain usable.

## Risk & Counterarguments
The strongest objection is that ordinary wall-temperature control may perform almost as well. The mismatched-stone test must therefore compare both methods at equal power; without a clear gain in conversion, reactivity or energy cost, the auction should be dropped. Other risks include uneven stone flow, dust in meters, alloy creep, lime sticking, and one lane's pulse disturbing another through the header. Local pressure sensors and an oversized control valve address the last. A lumped fit may also misread a badly channelled bed. CO2 leaks pose an asphyxiation hazard, so alarms, ventilation and fail-safe heater trips are required. Air permits, pressure safety, grid-market eligibility and CO2-storage rules vary by site.

## Open Questions & Future Research Directions
Key questions are how impurities, stone size and repeated looping alter G, C and pulse shape, and whether one calibration works across quarries. Tests should establish the smallest useful pressure step and whether coded pulse sequences improve accuracy in noisy plants. Axial heater segments could bid separately if pulse decay can resolve several plateau regions. Larger kilns may need grouped headers with staggered calls. Research should also measure lime reactivity under variable power, optimize lane overcapacity against real price histories, and test dolomite. Pairing the kiln with recovery of downstream lime-hydration heat could reduce whole-system energy below that of calcination alone.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis with a new central mechanism. The closest control art is [US 6,834,811](https://uspto.report/patent/grant/6,834,811), which allocates thermal resources by market. The closest pressure art found is [US4748010A](https://patents.google.com/patent/US4748010A/en), which lowers pressure to complete calcination. Neither, as described in the search excerpts, uses a common CO2-pressure step to measure each lane's remaining calcining inventory. The new combination is a shared equilibrium shift, time-gated lane responses, extraction of G and C, and conversion of those values into wear- and overburn-adjusted power bids. Parallel electric tubes, auctions and flexible demand are not claimed as new individually. Three searches cannot prove absence, so a professional search is still advisable.

## References & Prior Art Checks
Leilac and SaltX system descriptions come from the problem statement and recall. Linked items were reviewed as search excerpts, not full documents.

**Prior art searched:**

1. "electric calciner limestone CO2 pressure perturbation step response estimate residual carbonate conversion control heating power parallel tubes patent"
   - [US4748010A](https://patents.google.com/patent/US4748010A/en)
   - [Electrified drop-tube calciner model](https://ecp.ep.liu.se/index.php/sims/article/download/356/314/257)
2. "market-based control auction clearing price allocate heater power multiple furnace zones kiln thermal process bids patent"
   - [US 6,834,811](https://uspto.report/patent/grant/6,834,811)
   - [US8639392B2](https://patents.google.com/patent/US8639392B2/en)
3. "electrified lime kiln flexible operation electricity price indirectly heated calciner pure CO2 atmosphere demand response calcination multiple modules"
   - [Leilac flexibility paper](https://www.leilac.com/wp-content/uploads/2025/06/expanding-cements-energy-flexibility-ieee-pca-conference-paper-2025.pdf)
   - [Mitraki et al.](https://orbi.uliege.be/bitstream/2268/348969/1/Mitraki%20et%20al__manuscript%20lime.pdf)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/pressure-call-lime-kiln-that-auctions-electric-heat-among-parallel-limestone-lanes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-pressure-call-lime-kiln-that-auctions-electric-heat-among-parallel-limestone-lanes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-pressure-call-lime-kiln-that-auctions-electric-heat-among-parallel-limestone-lanes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Pressure-Call-Lime-Kiln-That-Auctions-Electric-Heat-Among-Parallel-Limestone-Lanes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Pressure-Call-Lime-Kiln-That-Auctions-Electric-Heat-Among-Parallel-Lim.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Pressure-Call-Lime-Kiln-That-Auctions-Electric-Heat-Among-Parallel-L.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1WkC_B2aGMyzyWWnpcB6soiTRfj-wGS9aC6HrDsn1vI)
- [View Implementation Guide on Arweave](https://arweave.net/iYAigNbyAAhyLGJxNvY5ti4l_GDATOJ9M2zBmoHmFS0)

**Suggested Citation:**
> Unpatentable.org (2026). *Pressure-Call Lime Kiln That Auctions Electric Heat Among Parallel Limestone Lanes.* Defensive Publication Series.
> https://unpatentable.org/innovation/pressure-call-lime-kiln-that-auctions-electric-heat-among-parallel-limestone-lanes

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Carbon Capture & Utilization",
  "published": "2026-12-25",
  "arweave_main_tx": "1WkC_B2aGMyzyWWnpcB6soiTRfj-wGS9aC6HrDsn1vI",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "iYAigNbyAAhyLGJxNvY5ti4l_GDATOJ9M2zBmoHmFS0",
  "value_unlocked": "$0.80B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
