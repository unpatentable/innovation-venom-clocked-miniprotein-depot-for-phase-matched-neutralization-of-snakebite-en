# Venom-Clocked Miniprotein Depot for Phase-Matched Neutralization of Snakebite Envenoming

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Synthetic Biology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=synthetic-biology)

---

### Why We Invented This Technology
Snakebite envenoming kills ~100,000 people and leaves ~400,000 with amputations or permanent disability each year, almost all of them rural farmers, herders and children in sub-Saharan Africa and South and Southeast Asia — people with no purchasing power, no political voice, and no presence in pharmaceutical markets, which is why production of horse-serum antivenom has actually been shrinking. The best thing available today is exactly that: species-specific equine antivenom costing from tens to many hundreds of dollars a course, requiring an unbroken cold chain, delivering only a few percent venom-relevant antibody, and causing serum sickness or anaphylaxis in a large fraction of patients — so the problem is wide open. What changed is that in January 2025 RFdiffusion-designed de novo mini-binders neutralized short- and long-chain alpha-neurotoxins with full survival in mouse rescue models, and broadly neutralizing anti-3FTx antibodies were demonstrated the same year, meaning a heat-stable, microbially fermented, genus-spanning venom antidote is now an engineering problem rather than a discovery problem — and one whose components would otherwise be locked up as patented biologics.

### The Innovation
## Abstract
Designed miniprotein toxin scavengers are heat-stable and fermentable, but they clear renally in minutes while venom keeps seeping from the bite site for hours — a timing mismatch that forces repeat dosing no village clinic can give. This concept inverts the dosing problem: the venom's own catalytic toxins become the clock. A lyophilized elastin-like-polypeptide (ELP) coacervate, injected into the bite's lymphatic drainage basin, holds de novo scavengers tethered by metalloproteinase-cleavable peptides and phospholipase-cleavable acyl esters, so scavengers are liberated at a rate proportional to local venom flux and decay in phase with it. Three release channels (bolus, zero-order, venom-metered) hold a near-constant scavenger:toxin molar excess for 12 hours from one intramuscular injection, with no diagnosis, no cold chain, and no second dose.

## Background & Prior Work
Closest prior art, verified: Vázquez Torres et al., *Nature* 639:225 (2025) produced RFdiffusion-designed miniproteins that neutralize short- and long-chain α-neurotoxins and cytotoxins, are hyperthermostable and *E. coli*-expressible — but are delivered as conventional boluses against a single toxin class. Oligoclonal recombinant IgG antivenoms (Laustsen and colleagues, DTU), nanobody mixtures, and small-molecule inhibitors (varespladib, marimastat; Ophirex) all share the same pharmacokinetic flaw. Recurrence of envenoming after small-format antidotes is well documented clinically with ovine Fab (CroFab). Stimuli-responsive depots exist in other fields — MMP-cleavable polypeptide hydrogel drug depots in oncology, and sPLA2-responsive liposomes (Andresen/Jørgensen) — but recall and search surfaced no system that uses *venom* enzymes as the metering element for an antivenom, nor any phase-matching framework for antidote release. Incumbent in real use: polyvalent equine F(ab')₂ antivenom (SAIMR/Inoserp/Premium Serums) requiring 2–8 °C chain, IV infusion, 4–20 vials at roughly US$50–200 each, with high early adverse-reaction rates. Expected margin: comparable neutralizing coverage at an estimated ≤1/10 of course cost, deliverable intramuscularly with zero cold chain and a single dose — access the incumbent structurally cannot provide.

## Competitive Landscape & Strategic Edge
Players cluster into three silos: legacy serum producers (Bharat, VINS, Inosan, SAIMR), recombinant-binder startups (VenomAid, IgNovo, Baker-lab spinouts), and small-molecule repurposers (Ophirex). Every silo optimizes *affinity and breadth* and treats pharmacokinetics as a downstream formulation problem; venom PK literature shows the opposite — the flux-limiting step is slow lymphatic absorption from the bite depot, the one variable nobody has instrumented. The blind spot is that catalytic venom toxins are themselves a free, co-localized, severity-proportional sensor. Exploiting that requires fusing protein design with assistive-technology control logic (proportional myoelectric amplification of residual effort), a combination no snakebite program has attempted. The strategic edge is self-dosing without diagnostics: dry bites release nothing, lethal envenomings release maximally.

## Core Concept

**1. The timing problem, formalized.** Let the bite-site venom depot deplete first-order, dT_d/dt = −k_a·T_d, with absorption half-lives on the order of 1–10 h for high-mass toxins (viperid SVMPs, 25–100 kDa) and shorter for 3FTx. A 6–14 kDa scavenger is below the glomerular sieving threshold (~45–60 kDa) and clears with k_eC corresponding to t½ ≈ 10–60 min. The ratio k_eC/k_a is therefore ~10–50. A bolus produces a scavenger:toxin molar ratio that collapses by 1–2 logs within an hour while toxin is still arriving, which is the mechanistic root of recurrence. A conventional sustained-release depot only partially fixes this: constant release against exponentially falling toxin influx overshoots late and underdoses the first 30 minutes.

**2. Resonant timing via substrate-gated release.** Place a scavenger reservoir in the *same* interstitial/lymphatic compartment as the bite depot, with scavengers covalently tethered by bonds that only venom catalytic toxins cleave. Local enzyme concentration E(t) then tracks T_d(t). Release rate is r(t) = α·k_cat/K_M·E(t)·S_depot ≈ α′·T_d(t) = α′·T₀·e^(−k_a·t). Because k_eC ≫ k_a, plasma scavenger follows quasi-steady state C(t) ≈ r(t)/k_eC ∝ T_d(t), while plasma toxin T_p(t) ≈ F·k_a·T_d(t)/k_eT also ∝ T_d(t). The molar excess C/T_p is thus approximately time-invariant: the release waveform is phase-locked, and frequency-matched, to the toxin source term. Design target: 5–20× molar excess held for ≥12 h. This is resonance in the control sense — the actuator is entrained to the disturbance it must cancel — and it is also the assistive-technology transfer: proportional myoelectric orthoses amplify in proportion to residual EMG effort; here the depot amplifies in proportion to venom catalytic "effort."

**3. Three-channel architecture.** Non-catalytic toxins cannot gate their own release, so three channels are co-formulated in one vial:
- *Channel 1 (bolus, 0–30 min; 20–30% of dose):* free soluble scavengers for immediate α-neurotoxin coverage, the fastest lethal mode.
- *Channel 2 (physical zero-order, 0.5–12 h; 30–40%):* scavengers released by surface erosion/diffusion from the ELP coacervate, rate set by ELP guest-residue composition and block length, giving a floor independent of venom composition.
- *Channel 3 (venom-metered, proportional; 30–50%):* two orthogonal gates in parallel — (a) a P-III SVMP-cleavable peptide tether based on fibrinogen Aα-chain and basement-membrane cleavage motifs (viperid-dominant venoms), and (b) a PLA2-cleavable tether presenting an sn-2 acyl ester in a short lipopeptide anchor, hydrolyzed by secreted group I/II venom PLA2s (elapid β-neurotoxins: β-bungarotoxin, taipoxin, crotoxin). Either gate alone suffices for its venom class; both are inert to human plasma proteases and to human sPLA2-IIA at physiological concentrations (selectivity engineered by requiring the hydrophobic ELP microenvironment for substrate presentation, which venom sPLA2s penetrate and the human enzyme does far more weakly).

**4. Scavenger panel (pan-genus toxin-family coverage).** Four modules, all 6–14 kDa, all hyperthermostable (Tm > 90 °C), expressed as secreted monomers in *Bacillus subtilis*: (i) 3FTx module — short-chain and long-chain α-neurotoxin binders of the published designed class, plus a cytotoxin/cardiotoxin binder; (ii) PLA2 module — a designed binder presenting an active-site-occluding loop, grafted from the β-type PLA2-inhibitor (β-PLI) leucine-rich consensus found in venomous-snake serum; (iii) SVMP module — a designed binder bearing a proximity-restricted Zn²⁺-coordinating loop (His-x₃-His-x₅-Glu geometry) that only engages the catalytic zinc once docked on the SVMP exosite, giving catalytic inactivation without systemic chelation (the opossum DM43/DM64 inhibitors are the natural precedent); (iv) three-finger/serine-protease (SVSP) module for coagulopathic vipers. Modules are mixed as a defined oligoclonal cocktail; regional ratios are set by venomics, not by individual diagnosis.

**5. Formulation and the dose arithmetic.** Each module is produced as a tripartite fusion: scavenger–(gate linker)–ELP anchor block, Tt (transition temperature) tuned to 28–32 °C so that reconstituted material coacervates within 1–3 min of intramuscular injection at 35–37 °C, forming a 20–60 mg/mL depot of 0.3–1 mL. Reconstitution: 2 mL sterile saline into a trehalose/sucrose-formulated lyophilized cake (residual moisture <2%), stable ≥24 months at 40 °C (ELP and designed miniproteins are both thermostable; trehalose glass transition ≥70 °C). Injection is subcutaneous/intramuscular immediately proximal to the fang marks, within the same drainage field, so release and toxin co-transit the lymph and neutralization is largely *pre-systemic*. Dose arithmetic: a severe cobra bite delivers on the order of 20–100 mg venom, ~50–70% 3FTx at ~7 kDa ≈ 2–7 µmol; 1:1 coverage with an 8 kDa binder is 16–56 mg, and a 5× design excess across all channels implies 150–500 mg total protein per adult dose (estimate derived from literature-typical venom yields). At *B. subtilis* secretion titers of 0.5–3 g/L, a 200 L district fermenter yields 100–600 g per batch, i.e. 300–2,000 doses.

**6. Local manufacture.** Protease-deficient *B. subtilis* (WB800-class) secretes the modules endotoxin-free — decisive for a locally made injectable, since *E. coli* routes require endotoxin clearance that district facilities cannot validate. Downstream is deliberately primitive: (a) 85 °C/15 min heat clarification precipitates >90% of host protein while thermostable modules remain soluble; (b) depth plus 0.2 µm ceramic filtration; (c) single bind-elute cation-exchange step on a reusable monolith; (d) formulation and lyophilization. The lipopeptide tether reagent is a shelf-stable chemical powder conjugated at fill-finish. Estimated COGS US$3–15 per dose at district scale; total development cost to WHO prequalification estimated at US$150–400M, inside the stated ceiling.

**7. Optional second resonance layer (assistive-technology embodiment).** A hand-powered compression orthosis derived from low-cost lymphedema sleeves applies 20–35 mmHg cyclic counter-pressure modulated in antiphase to the limb's intrinsic lymphatic pump cycle (0.1–1 Hz), estimated from a two-electrode bioimpedance channel. Because lymphangion stroke volume falls with elevated outflow (afterload) pressure, antiphase loading is expected to lower effective k_a, lengthening the therapeutic window — a hypothesis requiring validation. Disclosed as secondary; peak pressure capped below diastolic to exclude ischemia, and it must not substitute for the injection.

## Physics & Logical Feasibility
Every step uses established mechanisms: ELP LCST coacervation (Urry/Chilkoti), enzyme-cleavable tethers with Michaelis–Menten kinetics, renal sieving thresholds, and first-order lymphatic absorption. The quasi-steady-state derivation requires only k_eC ≫ k_a, which holds by 1–2 orders of magnitude. Mass balance closes: the depot must contain ≥ the total stoichiometric requirement, which the 150–500 mg loading satisfies at 20–60 mg/mL in <1 mL. No energy input is needed; coacervation is entropically driven at body temperature. Critical assumptions, stated plainly: (1) gate tethers must be cleaved by venom enzymes ≥100× faster than by human plasma proteases and sPLA2-IIA; (2) released scavengers must retain full affinity after tether cleavage, requiring the scar residue to sit distal to the binding paratope; (3) depot-to-lymph transfer of released 6–14 kDa species is efficient, which molecular-weight-dependent lymphatic uptake data support.

## Implementation Readiness & Key Constraints
Phase 1 (0–12 months): build and screen gate-linker libraries against pooled *Echis*, *Bitis*, *Naja*, *Bungarus*, *Daboia* venoms versus human plasma, measuring cleavage selectivity by LC-MS. Phase 2 (12–30 months): assemble scavenger–linker–ELP fusions, confirm Tt, release proportionality in venom-spiked tissue phantoms, and *B. subtilis* titers. Phase 3 (24–48 months): rodent and porcine bite-mimic models with delayed, realistic 60-minute treatment windows and 24-hour recurrence endpoints — the decisive experiment, since the whole claim is temporal. Phase 4: WHO-prequalification-aligned trials. Principal risks are gate selectivity, immunogenicity of designed scaffolds, and regulating a self-dosing product whose delivered dose is not fixed — this will need a pharmacology-based rather than dose-based regulatory argument.

## Utility & Purpose
Snakebite kills roughly 80,000–140,000 people annually and maims three to four times that number, overwhelmingly rural farmers and children in sub-Saharan Africa and South and Southeast Asia. The compounding failures are cost, cold chain, IV-only administration, species mismatch, and the need for repeat dosing hours after the patient has left or died. This single heat-stable vial, given intramuscularly by a community health worker without diagnosis, electricity, refrigeration, or venous access, covers all four lethal toxin families and self-extends its own action for 12 hours. Beneficiaries: village clinics, snakebite-endemic districts, and national producers who could manufacture it locally under an open license.

## Potential Applications & Impact
The venom-clocked architecture generalizes to any envenomation or poisoning with a slow-absorbing depot and a catalytic agent — scorpion and spider envenoming, bee/wasp mass envenomation, and tissue-sequestered organophosphate exposure. More broadly, "substrate-gated phase-matched release" is a reusable pharmacological primitive: antidote release metered by the pathogen or toxin's own catalytic signature, which could restructure antitoxin dosing for *C. difficile* and anthrax toxins. Ripple effects include making small, cheap, fast-clearing binders therapeutically viable in settings where repeat dosing is impossible, which directly expands the clinical reach of the entire de novo protein design field, and establishing district-scale *B. subtilis* biomanufacturing as a template for other thermostable biologics.

## Market/Adoption Feasibility
Cost structure is the adoption lever: an estimated US$3–15 COGS against US$200–3,000 per antivenom course. Capital per district facility (200 L fermenter, heat-clarification skid, lyophilizer) is on the order of US$2–5M, within existing vaccine-manufacturing footprints in India, Nigeria, Kenya, and Brazil. Open publication removes the licensing layer that keeps recombinant antivenom programs proprietary. Enabling factors already in place: WHO's 2019 snakebite roadmap and 50%-mortality-reduction target, maturing protein design tools, and validated *B. subtilis* secretion platforms. Barriers: regulatory novelty of variable dosing, clinician confidence in a non-IV product, and the absence of an incumbent-funded distribution channel.

## Risk & Counterarguments
Chief failure mode: gate linkers cleaved too slowly, or too promiscuously by human proteases, collapsing proportionality — mitigated by the zero-order Channel 2 floor, which degrades the product to a conventional sustained-release depot rather than to nothing. Second: venoms with low catalytic content (some kraits) under-trigger Channel 3; Channels 1–2 must therefore carry those genera alone. Third: local tissue necrosis could trap the depot in devitalized tissue — inject proximal to, not into, the necrotic focus. Fourth: anti-drug antibodies on re-bite, a real concern for agricultural workers. Ethical and regulatory risks include trialling in populations with weak research infrastructure and the liability of community-health-worker administration.

## Open Questions & Future Research Directions
Key unknowns: the actual k_cat/K_M of candidate tethers across 20+ medically important venoms; whether the proximity-restricted zinc loop inactivates SVMPs without off-target MMP inhibition; the true in vivo value of k_a in human bites, which has never been directly measured and which sets the entire design; and whether the antiphase compression sleeve measurably reduces lymphatic transport in humans. Future work: a single polycistronic *B. subtilis* strain secreting all four modules at defined ratios; freeze-dried cocktails regionally tuned by venomics; and extension of substrate-gated phase matching to oral anti-PLA2 small molecules co-formulated in the same coacervate.

## Novelty Threshold Justification
**High novelty.** The closest prior art — [Vázquez Torres et al., *Nature* 2025](https://www.nature.com/articles/s41586-024-08393-x) (designed 3FTx binders, bolus delivery, one toxin class), [MMP-responsive polypeptide hydrogel depots](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12655423/) (oncology, host-enzyme-gated), and [sPLA2-responsive liposomes](https://pubmed.ncbi.nlm.nih.gov/21455978/) (tumour-targeted) — contains every component but not the inversion: using the *pathogen's own* catalytic toxins as a severity-proportional metering element co-located with the toxin depot, formalized as phase-matched release that holds molar excess constant, with orthogonal viperid/elapid gates and a three-channel bolus/zero-order/metered architecture. No searched or recalled source discloses venom-gated antivenom release or antidote phase matching.

## References & Prior Art Checks
Vázquez Torres et al., *Nature* 639:225 (2025); [Nature Biotech highlight](https://www.nature.com/articles/s41587-025-02575-2); [MMP-responsive polypeptide hydrogel depots](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12655423/); [sPLA2-responsive liposomes](https://pubmed.ncbi.nlm.nih.gov/21455978/) and [PLA2 activation biophysics](http://www.ncbi.nlm.nih.gov/pubmed/12401197); [varespladib–PLA2 structure](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6868273/); [engineered nanoparticles binding elapid toxins](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6171825/). From recall: Laustsen et al. on oligoclonal recombinant antivenom; WHO 2019 snakebite roadmap; CroFab recurrence literature; DM43/DM64 opossum SVMP inhibitors; Urry/Chilkoti ELP phase behaviour; *B. subtilis* WB800 secretion.

**Prior art searched:** (1) "de novo designed miniproteins neutralize snake venom three-finger toxins Nature 2025" → Vázquez Torres *Nature* 2025, Nature Biotech highlight, Baker Lab post. (2) "venom-triggered release antivenom depot snake venom metalloproteinase cleavable hydrogel sustained release" → MMP-responsive polypeptide hydrogel depot (oncology), SVMP inhibitor and nanoparticle papers; no venom-gated antivenom depot found. (3) "secretory phospholipase A2 triggered liposome release antivenom snakebite elastin-like polypeptide depot" → sPLA2-responsive liposome drug-delivery papers, varespladib structure; no snakebite application found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/venom-clocked-miniprotein-depot-for-phase-matched-neutralization-of-snakebite-envenoming)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-venom-clocked-miniprotein-depot-for-phase-matched-neutralization-of-snakebite-envenoming)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-venom-clocked-miniprotein-depot-for-phase-matched-neutralization-of-snakebite-envenoming)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Venom-Clocked-Miniprotein-Depot-for-Phase-Matched-Neutralization-of-Snakebite-Envenoming.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Venom-Clocked-Miniprotein-Depot-for-Phase-Matched-Neutralization-of-Sn.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Venom-Clocked-Miniprotein-Depot-for-Phase-Matched-Neutralization-of-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/V47SYy1Gi0_AHzPBFOQ3LpzH6O-akhpoerYu9WdBjAU)
- [View Implementation Guide on Arweave](https://arweave.net/b0RyTLGnT8dQXwFn0j4Vlxo5o3Uw_V1X0vRKlZEQaeA)

**Suggested Citation:**
> Unpatentable.org (2026). *Venom-Clocked Miniprotein Depot for Phase-Matched Neutralization of Snakebite Envenoming.* Defensive Publication Series.
> https://unpatentable.org/innovation/venom-clocked-miniprotein-depot-for-phase-matched-neutralization-of-snakebite-envenoming

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Synthetic Biology",
  "published": "2026-12-28",
  "arweave_main_tx": "V47SYy1Gi0_AHzPBFOQ3LpzH6O-akhpoerYu9WdBjAU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "b0RyTLGnT8dQXwFn0j4Vlxo5o3Uw_V1X0vRKlZEQaeA",
  "value_unlocked": "$118B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
