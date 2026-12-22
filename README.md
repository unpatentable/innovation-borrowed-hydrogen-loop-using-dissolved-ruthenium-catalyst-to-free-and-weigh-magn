# Borrowed-Hydrogen Loop Using Dissolved Ruthenium Catalyst to Free and Weigh Magnets in Scrap

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Circular Economy Systems](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=circular-economy-systems)

---

### Why We Invented This Technology
Docket: open problem #12271 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
Scrap magnets are lost because plants must find them before removing them. This design reverses that order. Suspect parts enter hydrogen pods fed by isopropanol containing a dissolved ruthenium catalyst. The alcohol gives up hydrogen and becomes acetone only until a chemical equilibrium pressure is reached. NdFeB magnets absorb that hydrogen, crumble and demagnetise, so the reaction continues only where such magnets exist. Hydrogen taken up measures magnet mass without prior identification. Afterwards the same catalyst, held cooler, pulls leftover hydrogen back into acetone, emptying the pods for safe opening. The loop finds, weighs, frees and demagnetises magnets across vehicle, turbine, electronics and appliance scrap, without bulk hydrogen storage. It remains an untested integration of established chemistries.

## Background & Prior Work
The closest art is Hydrogen Processing of Magnet Scrap (HPMS). [US 8,734,714](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8734714) covers decrepitating magnets inside their assemblies, then separating the powder. [Rotor trials](https://www.sciencedirect.com/science/article/abs/pii/S0959652620341032) used 1.5 bar at room temperature and found high-dysprosium magnets slower to start. Decrepitation, extraction and demagnetisation by hydrogen are therefore known and not claimed here.

Reversible alcohol carriers are also known. [US 11,746,006](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11746006) describes an ethylene glycol system usable in both directions, and a [pincer-catalyst review](https://mdpi.com/2073-4344/10/7/773/htm) covers fast isopropanol dehydrogenation.

What differs is the coupling. A dissolved-catalyst equilibrium limits hydrogen pressure, magnet uptake drives turnover, the alcohol/ketone balance weighs the magnets, and a cooler zone of the same liquor evacuates the chamber.

## Competitive Landscape & Strategic Edge
HyProMag commercialises HPMS and [quotes 4–8 hours per cycle](https://hypromagusa.com/technology/). Veolia's Triade Electronique combines automated sorting with manual dismantling. Other routes include robotic disassembly, thermal demagnetisation and selective leaching. Most assume that magnet-bearing parts have already been identified, and treat hydrogen as a purchased consumable. The blind spot is that hydrogen uptake is itself a magnet-specific assay: ferrite magnets and induction motors consume essentially none. A second blind spot is end-of-cycle hydrogen, which is usually treated as something to vent. The strategic edge is one closed loop that handles uncertain feed, reports magnet content by product class, and suits sites where delivered hydrogen is awkward. HPMS with bottled hydrogen remains simpler where feed is already well sorted.

## Core Concept
**Governing equilibrium.** The working reaction is isopropanol ⇌ acetone + H₂. Standard thermodynamic data give ΔH ≈ +70 kJ/mol and ΔS ≈ +149 J/mol·K (liquid organics, gaseous H₂). For near-ideal liquor:

pH₂ = K(T) × (x_isopropanol / x_acetone)

K is about 0.011 bar at 100 °C and 0.00034 bar at 50 °C. At 100 °C, 1% acetone sets pH₂ near 1.1 bar and 2.5% sets it near 0.45 bar. At 50 °C with 1.8% acetone, equilibrium falls to about 0.02 bar. One liquor therefore lends hydrogen hot and reclaims it cool. Non-ideality will shift these values, so K must be calibrated on the actual liquor.

**Equipment (reference module, design estimates).**
- *Hot lender:* 1 m³ sparged vessel, 95–105 °C, 2.4–3.1 bar absolute.
- *Cool reclaimer:* 1 m³ vessel at 45–55 °C, exchanging liquor with the lender at about 1 m³/h through a recuperative plate exchanger.
- *Catalyst:* base-free Ru-MACHO-BH (a ruthenium PNP pincer complex) at 0.5 mM, or about 100 g ruthenium in 2 m³. Avoiding added base limits acetone aldol condensation, which would waste solvent and corrupt the balance.
- *Gas loop:* sealed blower, 5 °C condenser returning solvent to the lender, activated-carbon and drying beds, and inlet and return filters. The catalyst is non-volatile and never touches scrap.
- *Pods:* eight 250 L pressure vessels, each with a slowly rotating perforated basket (2–10 rpm) holding about 250 kg of parts.

Condensing the solvent leaves hydrogen-rich gas at the loop's total pressure. Pods therefore see about 2.4–3.1 bar H₂ without a hydrogen compressor.

**Front end.** Homogeneous catalysis cannot spot a magnet on a moving conveyor, so existing equipment does the coarse routing. A Hall or fluxgate array diverts any magnetised part, including ferrite. Shielded classes, such as sealed compressors and unknown rotors, are diverted by type. No magnet identification is required. Oils, refrigerants and batteries are removed first. Housings, coatings and rotor ends are then cropped, slotted or scored to expose fresh magnet surface. Turbine magnet segments stay on their back-iron with steel keepers in place until loaded, avoiding dangerous manual pulling.

**Operating sequence (about 8 hours).**
1. Load pods by product class, evacuate, and purge with nitrogen to below 1% oxygen; evacuate again.
2. Open pods to the loop at 20–60 °C. The liquor fills the free volume with about 210 mol H₂, then slows as it approaches equilibrium.
3. Magnets absorb roughly 2 mol H₂/kg, swell, fracture and lose coercivity. Falling gas pressure restarts dehydrogenation. Hold for 4 hours, extending for high-dysprosium feed or raising the lender to 110 °C within the vessel rating. Throttle any pod whose parts approach 150 °C.
4. Every 30 minutes, isolate each pod for 10 minutes and record temperature-corrected pressure decay.
5. Close the lender, cool pods below 40 °C, and circulate pod gas through the reclaimer for about 1.5 hours. Add nitrogen as carrier gas once pressure falls below 1 bar.
6. Purge to below 1 vol% H₂. Flush powder from the baskets with catalyst-free isopropanol, wet-screen at about 500 µm to remove nickel flakes and fragments, and collect powder wet under nitrogen.
7. Vacuum-dry the residual steel, copper and aluminium. Check surface field (target below 5 mT) and release to existing sorting lines. Parts that fail return to step 1 after further opening.

**The magnet balance.** With n_ac the acetone inventory and n_gas the free hydrogen:

m_magnet = (Δn_ac − Δn_gas) / h, where h ≈ 2.0 mol H₂/kg (calibrate; expected 1.8–2.2)

Acetone is measured by gas chromatography or infrared, and n_gas from pressure, temperature and known volume. For 100 kg of magnets, acetone rises from about 260 to 630 mol before reclaim and settles near 460 mol. The net 200 mol matches the uptake. With 1% analytical error, module-level uncertainty is about ±3 kg before uncertainty in h.

Pod isolation gives finer resolution. One kilogram of magnet absorbing 0.5 mol/h lowers pressure by about 12 mbar in 10 minutes in 180 L of free volume at 3 bar. A 0.2 K temperature error is worth about 2 mbar. The estimated detection limit is therefore 0.2–0.3 kg per pod, or roughly 0.1 wt%, once hydriding has started. A flat trace may also mean blocked access, so negative pods are sampled and re-cropped before their class is judged magnet-free.

Results are stored by product class in the traceability record. Classes repeatedly below a site-set break-even, initially 0.3 wt%, leave the route. Productive classes gain priority. As in an inter-museum loan, the record shows who borrowed what and what came back.

**Closing the loop.** Each 100 kg of magnets leaves 200 mol of acetone (11.6 kg) if its hydrogen departs with the powder. There are two options: distil the acetone off and add about 120 g isopropanol per kg of magnet, or vacuum-degas the powder and feed that hydrogen to the reclaimer.

**Optional ambitious embodiment.** Flooding pods with catalyst-bearing liquor would generate hydrogen inside narrow slots. Dirt could poison the catalyst, and liquid-film transport could stretch treatment of a 5 mm magnet to days. The gas-loop version is therefore primary.

## Physics & Logical Feasibility
Magnets hydride exothermically, releasing an estimated 150 kJ/kg. Two tonnes of mostly steel parts would warm about 20 K on average if 100 kg reacted adiabatically, though local heating is greater. Hydrogen release consumes about 140 kJ/kg of magnet, supplied to the lender by steam or electricity. Including solvent reflux at three times hydrogen demand, heat input is estimated at 0.5–1 kWh/kg magnet, excluding pumping and distillation.

Required net turnover is about 200 h⁻¹ in each vessel. The review above reports isopropanol dehydrogenation above 8,000 h⁻¹ at ppm loading, but near-equilibrium rates will be much lower and need measurement. Critical assumptions are that hydrogen reaches bare magnet, trace organics do not block hydriding, and one catalyst survives both temperature zones.

## Implementation Readiness & Key Constraints
Pressure vessels, solvent recovery, inert handling and HPMS are mature. The integrated loop is not at TRL 6 today; TRL 3–4 is a fair estimate. A credible path is:
- **Months 0–6:** 1 L liquor and 1 kg magnet tests; measure K, turnover, uptake and carryover effects.
- **Months 6–12:** 50 L pod with rotors, compressors, hard drives and loudspeakers; 50 lend/reclaim cycles.
- **Months 12–24:** one-pod, then eight-pod skid beside an existing dismantling line.

Stop if catalyst activity falls more than 30% over 50 cycles, or if clean-cylinder hydrogen outperforms loop gas by more than 25% in treatment time.

Dependencies include pressure-equipment and ATEX conformity, WEEE depollution and solvent-emission permits. The stated 16 December 2026 application date has passed, so a pilot needs a later call or direct partnership.

## Utility & Purpose
The design addresses the full upstream chain: coarse identification, magnet-specific confirmation, extraction, demagnetisation, separation and traceability. Its main benefit is tolerance of uncertainty, because a wrongly routed ferrite motor costs handling time and pod space but little hydrogen. Immediate beneficiaries are WEEE operators, vehicle dismantlers, turbine decommissioners and magnet recyclers. First uses would be mixed inverter compressors, e-bike hub motors, hard drives and vehicle rotors. Workers avoid pulling strong magnets by hand, and downstream steel lines receive parts that no longer cling. Recovered alloy powder can supply short-loop magnet making or chemical separation, reducing dependence on mined material.

## Potential Applications & Impact
One module running three cycles daily for 330 days would treat about 2,000 tonnes of parts annually. That equals 2.5% of an 80,000-tonne site's intake and could release 50–100 tonnes of magnets if feed contains 2.5–5%. Actual content must be measured. Larger candidate streams need parallel modules.

Pod data could give recyclers measured magnet yields by product class, improving dismantling priorities, producer-responsibility fees and digital product passports. The same lend/reclaim liquor could serve other intermittent hydriding tasks, including titanium scrap embrittlement and hydrogen-based alloy powder production. In the longer term, demand-driven chemical hydrogen may let small industrial sites use hydrogen processing without bulk storage. It would also give homogeneous catalysis a role as both reagent supply and measuring instrument.

## Market/Adoption Feasibility (If Applicable)
The skid fits after depollution and before existing shredding or metal sorting. Major costs are pods, inert-gas handling, opening tools and labour; no validated capital figure exists. Isopropanol make-up is small at about 0.12 kg/kg magnet before losses. Ruthenium inventory is about 100 g per module, so ligand cost and catalyst life matter more than metal quantity. Economics depend chiefly on magnet concentration, because handling cost scales with total parts mass. Operators could start with rich feeds, then admit poorer classes as measured yields justify. Adoption barriers include solvent permitting, freedom to operate around existing HPMS patents, and buyer specifications for oxygen, carbon and nickel.

## Risk & Counterarguments
The strongest objection is that bottled hydrogen with pressure-decay sensing captures much of the benefit. The loop must justify itself through hydrogen reclaim, self-limiting supply and avoided storage. It also replaces compressed gas with about 1.6 tonnes of flammable solvent, requiring bunding, inerting and relief systems. If acetone falls below 0.8%, equilibrium pressure rises, so an interlock must stop heating. Air leaks, oils or sulphur may deactivate the catalyst. Intact coatings can cause false negatives, and hydrides may release hydrogen slowly during reclaim. Powder remains pyrophoric once dry. Samarium-cobalt may not decrepitate at these pressures and needs separate handling after a residual-field check.

## Open Questions & Future Research Directions
Priority questions are how solvent traces affect hydriding onset and powder oxygen, whether Ru-MACHO-BH retains activity through repeated thermal cycling, and how uptake per kilogram varies with dysprosium content and corrosion. Researchers should compare loop gas with cylinder hydrogen on matched parts. Iron or manganese pincer catalysts could remove ruthenium. Higher-boiling pairs such as 2-octanol/2-octanone could reduce vapour hazard, though equilibrium and separation need recalculation. Pressure-decay curve shape might distinguish thin loudspeaker magnets from thick rotor blocks. A higher-pressure second stage could address samarium-cobalt. Open publication of class-level yields would show which products deserve targeted collection.

## Novelty Threshold Justification
**Medium Novelty: a cross-domain synthesis.** [US 8,734,714](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8734714) already covers hydrogen decrepitation inside assemblies, and [US 11,746,006](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11746006) covers a reversible alcohol-based carrier. The new combination comprises:
- a dissolved-catalyst alcohol/ketone equilibrium limiting decrepitation pressure;
- NdFeB uptake acting as the sink that drives catalytic turnover;
- magnet mass calculated from ketone gained minus free hydrogen;
- a cooler zone of the same liquor chemically evacuating the pods.

The three searches surfaced no document combining these features. They returned excerpts only, so this is not a legal novelty or freedom-to-operate opinion. Merely substituting the hydrogen source could be considered obvious; the coupled measurement and reclaim functions carry the inventive argument.

## References & Prior Art Checks
- [US 8,734,714, Magnet recycling](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8734714)
- [Extraction of NdFeB magnets from automotive rotors using hydrogen](https://www.sciencedirect.com/science/article/abs/pii/S0959652620341032)
- [Review of NdFeB hydrogenation recycling parameters](https://pmc.ncbi.nlm.nih.gov/articles/PMC10210235/)
- [HyProMag USA technology](https://hypromagusa.com/technology/)
- [Pincer catalyst review](https://mdpi.com/2073-4344/10/7/773/htm)
- [US 11,746,006, ethylene glycol hydrogen system](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11746006)

**Prior art searched:**
1. "hydrogen decrepitation NdFeB magnet recycling using liquid organic hydrogen carrier or alcohol dehydrogenation as in-situ hydrogen source, isopropanol acetone, molecular catalyst". Top result used: NdFeB hydrogenation review.
2. "patent hydrogen processing magnet scrap HPMS recover rare earth magnets from assemblies rotors hard drives demagnetised powder hydrogen recovery reuse pressure uptake monitoring". Top results used: US 8,734,714; rotor paper; HyProMag.
3. "reversible 2-propanol acetone hydrogen storage homogeneous ruthenium PNP pincer catalyst same catalyst dehydrogenation and hydrogenation low temperature hydrogen release supplying metal hydride or metal powder hydriding". Top results used: pincer review; US 11,746,006.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/borrowed-hydrogen-loop-using-dissolved-ruthenium-catalyst-to-free-and-weigh-magnets-in-scrap)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-borrowed-hydrogen-loop-using-dissolved-ruthenium-catalyst-to-free-and-weigh-magnets-in-scrap)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-borrowed-hydrogen-loop-using-dissolved-ruthenium-catalyst-to-free-and-weigh-magnets-in-scrap)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Borrowed-Hydrogen-Loop-Using-Dissolved-Ruthenium-Catalyst-to-Free-and-Weigh-Magnets-in-Scrap.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Borrowed-Hydrogen-Loop-Using-Dissolved-Ruthenium-Catalyst-to-Free-and-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Borrowed-Hydrogen-Loop-Using-Dissolved-Ruthenium-Catalyst-to-Free-an.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/AJqpO0ucDSgWhT7kgAlfEhOxidMXEfJuZLgTnFAN408)
- [View Implementation Guide on Arweave](https://arweave.net/q02QfHHbnmOnDMKsX5G8METr2AV8Zjd8wkSw_wqv4DM)

**Suggested Citation:**
> Unpatentable.org (2026). *Borrowed-Hydrogen Loop Using Dissolved Ruthenium Catalyst to Free and Weigh Magnets in Scrap.* Defensive Publication Series.
> https://unpatentable.org/innovation/borrowed-hydrogen-loop-using-dissolved-ruthenium-catalyst-to-free-and-weigh-magnets-in-scrap

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Circular Economy Systems",
  "published": "2026-12-22",
  "arweave_main_tx": "AJqpO0ucDSgWhT7kgAlfEhOxidMXEfJuZLgTnFAN408",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "q02QfHHbnmOnDMKsX5G8METr2AV8Zjd8wkSw_wqv4DM",
  "value_unlocked": "$0.15B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
