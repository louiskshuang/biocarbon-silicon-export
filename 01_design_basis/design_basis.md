# Design Basis — Wood-to-Biocarbon for Silicon/Semiconductor Feedstock

| Metadata | Value |
| :--- | :--- |
| **Document ID** | `DB-001` |
| **Version** | `v0.1 — Draft` *(update to `v1.0 — Frozen` at Week 1 Sunday Gate)* |
| **Author** | `[Louis Huang]` |
| **Last Updated** | `[2026-12-24]` |
| **Downstream Consumers** | `02_simulation/python/`, `03_drawings_cad/`, `04_economics_lca_safety/`, `05_brief/` |

### Revision Log
| Version | Date | Author | Summary of Changes | Status |
| :--- | :--- | :--- | :--- | :--- |
| `v0.1` | `[YYYY-MM-DD]` | `[Name]` | Initial template created | Draft |
| `v1.0` | `[TBD]` | `[Name]` | Literature values populated; basis frozen for Week 2 Python build | Pending |

> **Unit & Basis Convention**
> * **Moisture basis:** Always label explicitly as `wt% wb` (wet basis / as-received), `wt% db` (dry basis), or `wt% daf` (dry ash-free).
> * **Energy basis:** Specify `LHV` vs. `HHV` on every heating value; default to **LHV** for combustion/energy balances unless noted.
> * **Mass/Flow basis:** Metric tonnes (`t = 1,000 kg`), `tpa` = metric tonnes per annum, `ppmw` = mg/kg dry basis.
> * **Currency basis:** State `CAD` or `USD` explicitly, with FX rate and date logged in Section 7.

---

## 1. Plant Capacity, Operating Schedule & Site Basis

| Parameter | Value / Placeholder | Units | Basis / Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Finished Biocarbon Output (dry)** | `15,000` *(INITIAL TARGET)* | `tpa db` | Post-leach, post-briquette dry product | Project Basis |
| **Target Plant Availability / Operating Hours** | `[TBD — 8,100]` | `hr/yr` | Account for scheduled kiln turnarounds | `[REF-XX]` |
| **Nominal Stream Factor** | `[Calculated: hr/8760]` | `%` | Derived from operating hours | Calc |
| **Nominal Biocarbon Rate** | `[Calculated]` | `kg/hr db` | Output / Operating Hours | Calc |
| **Estimated Dry Wood Feed (auto-updated in Py)** | `~50,000` *(INITIAL TARGET)* | `tpa db` | Dependent on char yield & leaching loss | Calc |
| **Estimated Green Wood Feed (as-received)** | `~100,000` *(INITIAL TARGET)* | `tpa wb` | At ~50 wt% wb moisture | Calc |
| **Project Operating Life** | `[TBD — e.g., 20]` | `yr` | Used in Week 5 DCF / NPV | `[REF-XX]` |
| **Plant Site Zone (Generic)** | `Coastal sawmill corridor` | — | Colocated or short-haul from sawmill residue | Project Basis |
| **Target Export Port** | `Port of Vancouver to Shanghai` | — | Check deep-sea bulk/container terminal access | Project Basis |
| **Ambient Reference Temperature (`T_ref`)** | `15` | `°C` | Thermodynamic enthalpy datum | Basis |
| **Ambient Reference Pressure (`P_ref`)** | `101.325` | `kPa` | Sea-level basis | Standard |
| **Site Ambient Air Humidity (design)** | `[TBD]` | `% RH` | Affects dryer duty & post-gate re-wetting | `[REF-XX]` |
| **Primary Electricity Source** | `BC Hydro industrial grid` | — | Verify current tariff & emission factor | `[REF-XX]` |
| **Startup / Backup Fuel** | `Natural gas` | — | Kiln preheat & upset trimming only | Basis |
| **Process / Wash Water Source** | `Municipal surface water + RO/DI` | — | Verify water-treatment discharge constraint | Basis |

---

## 2. Wood Residue Feedstock Specification

### 2.1 Feedstock Identity & Physical Properties
| Parameter | Nominal | Low / High Range | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wood Species / Blend** | `Douglas fir` | — | — | Specify bark-free vs. bark wt% (bark raises ash) | `[REF-02a]` |
| **Residue Form** | `Sawmill chips` | — | — | Must match reactor feed tolerance | Project Basis |
| **Bark Content** | `1.0` | `0.5 - 2.0` | `wt% db` | Major driver of Ca, K, and total ash | `[REF-02b]` + Choice |
| **As-Received Moisture** | `50` | `48-54` | `wt% wb` | Input to Monte Carlo moisture drift | `[REF-02c]` |
| **Target Dryer Outlet Moisture** | `10.0` | `10.0 - 15.0` | `wt% wb` | Entering pyrolysis kiln | `[REF-02d]` |
| **Bulk Density (as-received)** | `266` | `250-350` | `kg/m³` | Silo, conveyor, and truck volume sizing | `[REF-02e]` + Calc |
| **Particle Size (`d50` / max screen)** | `15.0` | `5.0 – 30.0` | `mm` | Heat transfer limit in slow pyrolysis | `[REF-02f]` |
| **Specific Heat Capacity (`Cp,dry`)** | `2.7` | — | `kJ/(kg·K)` | Correlation vs. temperature if used | `[REF-02g]` |
| **HHV (dry basis)** | `21.05` | `[Low – High]` | `MJ/kg db` | Cross-check via Channiwala–Parikh or lit | `[REF-02h]` |
| **LHV (dry basis)** | `19.68` | `[Low – High]` | `MJ/kg db` | Adjust for H content | `[REF-02h]` |

### 2.2 Proximate & Ultimate Analysis
| Property | Nominal | Std Dev / CV (%) | Units | Basis | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Moisture (as-received)** | `Not reported` | `Not reported` | `wt%` | `wb` | `[REF-02h]` |
| **Volatile Matter (VM)** | `81.50` | `Not reported` | `wt%` | `db` | `[REF-02h]` |
| **Fixed Carbon (FC)** | `17.70` | `Not reported` | `wt%` | `db` | `[REF-02h]` |
| **Ash content** | `0.80` | `Not reported` | `wt%` | `db` | `[REF-02h]` |
| *Proximate Sum Check (VM + FC + Ash)* | *100.0* | — | `wt%` | `db` | *Check* |
| **Carbon (C)** | `52.30` | — | `wt%` | `db` | `[REF-02h]` |
| **Hydrogen (H)** | `6.30` | — | `wt%` | `db` | `[REF-02h]` |
| **Nitrogen (N)** | `0.10` | — | `wt%` | `db` | `[REF-02h]` |
| **Sulfur (S)** | `0.02` | — | `wt%` | `db` | `[REF-02h` |
| **Oxygen (O)** | `40.48` | — | `wt%` | `db` | *Calc* |
| *Ultimate Sum Check with halides* | *100.0* | — | `wt%` | `db` | *Check* |

### 2.3 Feedstock Ash Oxides & Trace Elements *(Critical for MG-Si / Semiconductor)*
| Element / Oxide | Nominal | Low – High Range | Std Dev (for SPC) | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SiO₂** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Inert/low issue vs. Al/Fe/Ti in Si furnace | `[REF-XX]` |
| **CaO** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Typically dominant softwood ash oxide | `[REF-XX]` |
| **K₂O** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Catalyzes cracking; lowers ash melting pt | `[REF-XX]` |
| **MgO** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | — | `[REF-XX]` |
| **Na₂O** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Alkali slagging / kiln fouling | `[REF-XX]` |
| **Fe₂O₃** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Tracks Fe impurity carry-over | `[REF-XX]` |
| **Al₂O₃** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Tracks Al impurity carry-over | `[REF-XX]` |
| **P₂O₅** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Tracks P impurity (hard dopant!) | `[REF-XX]` |
| **TiO₂** (in ash) | `[TBD]` | `[TBD]` | — | `wt% of ash` | Tracks Ti carry-over | `[REF-XX]` |
| **Boron (B)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | Critical p-type dopant in polysilicon | `[REF-XX]` |
| **Phosphorus (P)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | Critical n-type dopant in polysilicon | `[REF-XX]` |
| **Iron (Fe)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | Key MG-Si grade limiter | `[REF-XX]` |
| **Aluminum (Al)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | Key MG-Si grade limiter | `[REF-XX]` |
| **Titanium (Ti)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | Downstream purification burden | `[REF-XX]` |
| **Calcium (Ca)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | Impacts furnace slag & leaching acid demand | `[REF-XX]` |
| **Potassium (K)** *(raw wood)* | `[TBD]` | `[TBD]` | `[TBD]` | `ppmw db` | High leachability; alkali carryover | `[REF-XX]` |

---

## 3. Slow Pyrolysis & Vapor Recovery Basis

### 3.1 Reactor Operating Conditions
| Parameter | Nominal | Range (Sensitivity) | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Reactor Technology** | `[Auger / Rotary kiln]` | — | — | Indirectly heated preferred for clean NCG | `[REF-XX]` |
| **Pyrolysis Temperature (Peak)** | `[TBD — 550–600 init.]` | `[Low – High]` | `°C` | Higher T raises Fixed C, drops char yield | `[REF-XX]` |
| **Operating Pressure** | `[TBD — slight positive/neg]` | `[kPag]` | `kPag` | Slight vacuum vs. slight +P (safety trade-off) | `[REF-XX]` |
| **Solids Residence Time** | `[TBD]` | `[Low – High]` | `min` | Slow pyrolysis regime | `[REF-XX]` |
| **Heating Rate** | `[TBD]` | `[Low – High]` | `°C/min` | Low rate maximizes char & pore structure | `[REF-XX]` |
| **Purge / Inert Gas** | `[N₂ / recirculated flue gas]` | — | — | Target max O₂ `< 2 vol%` (verify safety limit) | `[REF-XX]` |

### 3.2 Product Mass Yields (Basis: `100.0 wt%` dry wood entering kiln)
| Product Fraction | Nominal | Low – High Range | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Solid Char (Raw Biocarbon)** | `[TBD — ~30 init.]` | `[Low – High]` | `wt% dry wood` | — | `[REF-XX]` |
| **Condensables — Organics (Bio-oil)** | `[TBD]` | `[Low – High]` | `wt% dry wood` | Combined with reaction water if lumped | `[REF-XX]` |
| **Condensables — Reaction Water** | `[TBD]` | `[Low – High]` | `wt% dry wood` | Distinct from residual feed moisture | `[REF-XX]` |
| **Non-Condensable Gas (Syngas/NCG)** | `[TBD]` | `[Low – High]` | `wt% dry wood` | — | `[REF-XX]` |
| *Mass Balance Closure Check* | *100.0* | — | `wt% dry wood` | Tolerance in Python: `±0.1%` | *Check* |

### 3.3 Raw Pyrolysis Product Properties
**Solid Char (Pre-Leach):**
| Property | Value | Units | Basis | Notes | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Fixed Carbon / VM / Ash | `[TBD / TBD / TBD]` | `wt%` | `db` | Sum = 100%; compare ash retention factor (~100% of wood metals stay in char) | `[REF-XX]` |
| Elemental C / H / N / S / O | `[TBD]` | `wt%` | `db` or `daf` | Check volatilization of S / Cl if modeled | `[REF-XX]` |
| HHV / LHV | `[TBD / TBD]` | `MJ/kg` | `db` | — | `[REF-XX]` |
| `Cp,char` | `[TBD]` | `kJ/(kg·K)` | `db` | Used for char cooler duty | `[REF-XX]` |
| BET Surface Area / Porosity | `[TBD]` | `m²/g` | `db` | Relevant to furnace reactivity & passivation | `[REF-XX]` |
| Trace Element Enrichment Factor | `[Calculated or lit]` | `ratio` | `char / wood` | Check whether B/P/K partially volatilize at T_pyr | `[REF-XX]` |

**Bio-Oil / Aqueous Condensate:**
| Property | Value | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| Water Content (total condensate) | `[TBD]` | `wt%` | Drives LHV & whether co-fired vs. condensed | `[REF-XX]` |
| HHV / LHV (as-condensed) | `[TBD / TBD]` | `MJ/kg` | — | `[REF-XX]` |
| Density (`@ 20°C`) & Viscosity (`@ 40°C`) | `[TBD / TBD]` | `kg/m³` / `cP` | Pump & burner sizing | `[REF-XX]` |
| pH / Total Acid Number (TAN) | `[TBD]` | — / `mg KOH/g` | Drives 316L SS vs. carbon steel metallurgy | `[REF-XX]` |

**Non-Condensable Gas / Syngas (Dry Basis, `100.0 vol%`):**
| Component | Nominal (`vol%`) | Range | MW (`g/mol`) | LHV (`MJ/Nm³`) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CO** | `[TBD]` | `[TBD]` | 28.01 | `[TBD]` | `[REF-XX]` |
| **CO₂** | `[TBD]` | `[TBD]` | 44.01 | 0.00 | `[REF-XX]` |
| **CH₄** | `[TBD]` | `[TBD]` | 16.04 | `[TBD]` | `[REF-XX]` |
| **H₂** | `[TBD]` | `[TBD]` | 2.02 | `[TBD]` | `[REF-XX]` |
| **C₂+ (C₂H₄, C₂H₆, etc.)** | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[REF-XX]` |
| **N₂ (if purge dilution included)** | `[TBD]` | — | 28.01 | 0.00 | Basis |
| *Total / Mixture LHV* | *100.0* | — | *Calc* | *Calc* | *Check* |

### 3.4 Heat Recovery, Dryer & CHP Integration Parameters
| Parameter | Value | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Enthalpy / Heat of Pyrolysis (`ΔH_pyr`)** | `[TBD]` | `kJ/kg dry wood` | State sign convention (+ endo / − exo) | `[REF-XX]` |
| **Kiln Wall / Shell Heat Loss** | `[TBD — e.g., 5–10%]` | `% of duty` | Design allowance | `[REF-XX]` |
| **Rotary Dryer Thermal Efficiency / Loss** | `[TBD]` | `MJ/kg H₂O evap` | Typical range vs. latent heat of vaporization | `[REF-XX]` |
| **Dryer Inlet / Exhaust Gas Temp** | `[TBD / TBD]` | `°C` | Avoid chip ignition inlet / condensation outlet | `[REF-XX]` |
| **Quench Condenser Outlet Gas Temp** | `[TBD]` | `°C` | Controls vapor slip into syngas combustor | `[REF-XX]` |
| **Combustor Excess Air** | `[TBD — e.g., 15–25%]` | `%` | Complete CO/VOC destruction | `[REF-XX]` |
| **Minimum Stack Exhaust Temp** | `[TBD]` | `°C` | Above acid/water dew point | `[REF-XX]` |
| **Heat Exchanger `ΔT_min` (Pinch)** | `[TBD — e.g., 10–20]` | `°C` | Gas-to-gas vs. gas-to-liquid | Basis |
| **Thermal Oil / Steam Loop Conditions** | `[TBD]` | `°C / kPag` | If using CHP turbine or indirect kiln jacket | Basis |
| **CHP Electrical Efficiency *(if power gen)*** | `[TBD or N/A]` | `%` | Only if surplus heat justifies steam/ORC | `[REF-XX]` |

---

## 4. Demineralization (Acid Leaching), Washing & Briquetting Basis

### 4.1 Acid Leaching & Rinsing Conditions
| Parameter | Value | Range | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Acid Reagent Selected** | `[e.g., HCl / Citric / Formic / H₂SO₄]` | — | — | Note Cl residue risk (HCl) vs. S risk (H₂SO₄) | `[REF-XX]` |
| **Acid Concentration** | `[TBD]` | `[Low – High]` | `M` or `wt%` | — | `[REF-XX]` |
| **Liquid-to-Solid (L:S) Ratio** | `[TBD]` | `[Low – High]` | `kg liq / kg char` | Drives tank size & acid cost | `[REF-XX]` |
| **Leach Temperature** | `[TBD]` | `[Low – High]` | `°C` | Ambient vs. heated (check steam load) | `[REF-XX]` |
| **Leach Residence Time** | `[TBD]` | `[Low – High]` | `min` | — | `[REF-XX]` |
| **Char Mass Loss During Leaching** | `[TBD]` | `[Low – High]` | `wt% db` | Ash + minor soluble organics lost | `[REF-XX]` |
| **DI/Wash Water Ratio** | `[TBD]` | — | `kg water / kg char` | Target outlet rinse pH / conductivity | `[REF-XX]` |
| **Neutralizing Agent (Waste Liquor)** | `[e.g., Ca(OH)₂ or NaOH]` | — | — | Neutralize spent acid to pH `[6.5–8.5]` | `[REF-XX]` |
| **Filter Cake Moisture (after press)** | `[TBD]` | — | `wt% wb` | Sets post-leach drying load | `[REF-XX]` |
| **Closed-Loop Water Recycle Fraction** | `[TBD]` | — | `%` | Trade-off vs. TDS buildup | Basis |

### 4.2 Target Elemental Removal Efficiencies (`%` Removed from Raw Char)
| Species | Nominal (`%`) | Low – High Range (`%`) | Basis / Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Total Ash** | `[TBD]` | `[Low – High]` | Overall ash reduction | `[REF-XX]` |
| **K** | `[TBD]` | `[Low – High]` | Typically highly water/acid-soluble | `[REF-XX]` |
| **Na** | `[TBD]` | `[Low – High]` | Typically highly leachable | `[REF-XX]` |
| **Ca** | `[TBD]` | `[Low – High]` | Dissolves well in dilute mineral/organic acid | `[REF-XX]` |
| **Mg** | `[TBD]` | `[Low – High]` | — | `[REF-XX]` |
| **Fe** | `[TBD]` | `[Low – High]` | Check acid strength dependence | `[REF-XX]` |
| **Al** | `[TBD]` | `[Low – High]` | Partially bound in aluminosilicates | `[REF-XX]` |
| **Ti** | `[TBD]` | `[Low – High]` | Often refractory | `[REF-XX]` |
| **P** | `[TBD]` | `[Low – High]` | Track carefully for polysilicon grade impact | `[REF-XX]` |
| **B** | `[TBD]` | `[Low – High]` | Often organically bound / notoriously stubborn | `[REF-XX]` |

### 4.3 Briquetting, Binder & Post-Upgrading Properties
| Parameter | Value | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Binder Type** | `[e.g., Starch / Lignosulfonate / Bio-pitch]` | — | Audit binder ash, S, P, B, Na contribution! | `[REF-XX]` |
| **Binder Dosage** | `[TBD]` | `wt% of dry char` | — | `[REF-XX]` |
| **Binder Ash / Key Impurities** | `[TBD]` | `wt% / ppmw` | Add to finished product impurity balance | `[REF-XX]` |
| **Post-Briquette Cure/Dry Temp** | `[TBD]` | `°C` | Sets mechanical strength & moisture | `[REF-XX]` |
| **Finished Moisture Target (Ex-Plant)** | `[TBD — e.g., < 5–8]` | `wt% wb` | Critical for shipping & furnace safety | `[REF-XX]` |
| **Target Lump / Briquette Size** | `[TBD]` | `mm` | Match submerged-arc furnace (SAF) bed porosity | `[REF-XX]` |
| **Briquette Bulk Density** | `[TBD]` | `kg/m³` | Impacts container payload & freight cost | `[REF-XX]` |
| **Mechanical Durability / Crush Strength** | `[TBD]` | `N or MPa / % fines` | Resist attrition during port loading & sea transit | `[REF-XX]` |

---

## 5. MG-Si / Silicon-Precursor Reductant Spec & Petcoke Baseline

> *Reference Carbothermic Reaction:* `SiO₂ + 2C → Si + 2CO` (note: stoichiometric ratio is `~0.855 kg C / kg Si`; actual furnace consumption exceeds stoichiometry due to SiO loss & bed conditions — log literature value below).

### 5.1 Feedstock Specification & Fossil Benchmark Comparison
| Parameter | Units | Target Biocarbon Spec *(Max/Min)* | Petcoke Baseline *(Typical)* | Met. Coal Baseline *(Optional)* | Downstream MG-Si / Siemens Impact | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Fixed Carbon** | `wt% db` | `≥ [TBD]` | `[TBD]` | `[TBD]` | Primary reductant capacity | `[REF-XX]` |
| **Volatile Matter** | `wt% db` | `[TBD range]` | `[TBD]` | `[TBD]` | Off-gas/flaring & thermal balance in SAF | `[REF-XX]` |
| **Total Ash** | `wt% db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Slag volume & metal contamination | `[REF-XX]` |
| **Moisture (at furnace)** | `wt% wb` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Furnace energy penalty & steam blow risk | `[REF-XX]` |
| **Sulfur (S)** | `wt% db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | SOx emissions & downstream corrosion | `[REF-XX]` |
| **SiO₂ Reactivity Index** | `[Unit]` | `[TBD]` | `[TBD]` | `[TBD]` | Advantage of porous biocarbon vs. petcoke | `[REF-XX]` |
| **Electrical Resistivity** | `[Ω·cm / Ω·m]` | `[TBD]` | `[TBD]` | `[TBD]` | SAF electrode penetration control | `[REF-XX]` |
| **Boron (B)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Hard to remove before TCS distillation; p-dopant | `[REF-XX]` |
| **Phosphorus (P)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Hard dopant in electronic/solar Si | `[REF-XX]` |
| **Iron (Fe)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Directly contaminates MG-Si grade (e.g., 2202/3303/441) | `[REF-XX]` |
| **Aluminum (Al)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Directly contaminates MG-Si grade | `[REF-XX]` |
| **Titanium (Ti)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Reduces Si grade & complicates refining | `[REF-XX]` |
| **Calcium (Ca)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Impacts slag/refining step | `[REF-XX]` |
| **Potassium (K) / Sodium (Na)** | `ppmw db` | `≤ [TBD]` | `[TBD]` | `[TBD]` | Furnace alkali cycling & refractory wear | `[REF-XX]` |

### 5.2 Substitution & Reference Furnace Basis
| Parameter | Value | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Reference MG-Si Grade Targeted** | `[e.g., chemical-grade / 441 / 3303 / solar-precursor]` | — | Define explicitly before locking B/P/Fe/Al caps | `[REF-XX]` |
| **Carbon Equivalence / Substitution Ratio** | `[Calculated: FC_biocarbon / FC_petcoke]` | `t bio / t petcoke` | Basis for LCA & landed-cost parity (`$/t Fixed C`) | Calc |
| **Target Reductant Blend Ratio** | `[e.g., 25% / 50% / 100%]` | `% of Fixed C` | Note full replacement limits (strength/resistivity) | `[REF-XX]` |
| **Actual Furnace Carbon Demand** | `[TBD]` | `t Fixed C / t MG-Si` | Literature industrial benchmark (vs. `0.855` stoich) | `[REF-XX]` |

---

## 6. Batch Quality, SPC & Analytical Test Plan

| Parameter | Value / Placeholder | Notes |
| :--- | :--- | :--- |
| **Export Lot / Batch Size** | `[TBD — e.g., 75 t or 100 t]` | Align with container group or vessel lot |
| **Lots per Year** | `[Calculated]` | Output / Lot Size |
| **Monte Carlo Sample Size** | `200` *(INITIAL TARGET)* | Drives Week 3 `Cp` / `Cpk` & control charts |
| **Target Capability (`Cpk`)** | `≥ 1.33` *(INITIAL TARGET)* | Standard industrial capability benchmark |
| **Key CTQ Variables Tracked** | `Moisture`, `Ash`, `Fixed C`, `B`, `P`, `Fe`, `Al` | Log LSL/USL directly from Section 5.1 |
| **Analytical Methods (Verify Current Ed.)** | Proximate/TGA: `[ASTM/ISO TBD]` · Ultimate/CHNS: `[TBD]` · Trace Metals (ICP-MS / ICP-OES): `[TBD]` · Calorimetry: `[TBD]` · Ash Composition: `[TBD]` | Record standard ID + current year |

---

## 7. Post-Gate Packaging, Export Logistics & Commercial Basis

### 7.1 Passivation, Conditioning & Storage (At Plant Gate)
| Parameter | Value | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Cooling Exit Temp (Post-Kiln/Dryer)** | `[TBD — e.g., < 40]` | `°C` | Before bulk exposure to air | `[REF-XX]` |
| **O₂ Passivation Hold Time** | `[TBD]` | `hr` | Mitigates exothermic re-oxidation in transit | `[REF-XX]` |
| **On-Site Buffer Storage Capacity** | `[TBD — e.g., 14–30]` | `days` | Covers rail/vessel schedule disruptions | Basis |
| **Moisture Re-Absorption Protection** | `[Sealed silos / desiccated or lined FIBCs]` | — | Verify max allowable RH exposure | `[REF-XX]` |

### 7.2 Packaging Mode Comparison
| Attribute | Option A: FIBC "Super Sacks" in ISO Containers *(Base)* | Option B: Loose Bulk Vessel / Hold *(Alt)* | Source |
| :--- | :--- | :--- | :--- |
| **Unit Bag / Cargo Payload** | `[e.g., 0.8–1.0 t/FIBC; 20–24 t/40'HC or 20']` | `[e.g., handysize / parcel tonne lot]` | `[REF-XX]` |
| **Weight-Out vs. Cube-Out Check** | `[Verify using briquette bulk density!]` | `[Stowage factor m³/t]` | Calc |
| **Moisture Liner / Dust Containment** | `[PE inner liner + dust-tight woven PP]` | `[Hatch sealing / weather-deck risk]` | `[REF-XX]` |
| **Packaging Cost** | `[TBD $/t]` | `[TBD $/t]` | `[REF-XX]` |
| **Suitability for High-Purity Spec** | High (lot segregation, low contamination) | Lower (cross-contamination / fines risk) | Qualitative |

### 7.3 Inland Haul, Port Handling & Ocean Freight (`Incoterms 2020`)
| Parameter | Value / Placeholder | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Inland Transport Mode** | `[Truck / Rail / Intermodal]` | — | Origin → Export Port | Basis |
| **Inland Distance** | `[TBD]` | `km` | Match chosen site zone → BC port | Map |
| **Inland Freight Rate** | `[TBD]` | `$/t` *(or `$/t·km`)* | Cite public freight benchmark + date | `[REF-XX]` |
| **Port Handling / Wharfage / Stuffing (THC)** | `[TBD]` | `$/t` | Terminal load-on / container stuffing | `[REF-XX]` |
| **Export Customs / Docs / Testing Certs** | `[TBD]` | `$/shipment` or `$/t` | COA, Bill of Lading, SDS, Phytosanitary (if req.) | `[REF-XX]` |
| **Destination Port (Asia-Pacific)** | `[e.g., Busan / Yokohama / Kaohsiung / Shanghai]` | — | State exact port pair | Basis |
| **Ocean Transit Distance & Duration** | `[TBD]` / `[TBD]` | `nm` / `days` | Used in LCA `t·km` & working capital calc | `[REF-XX]` |
| **Ocean Freight Rate (Container vs. Bulk)** | `[TBD]` | `$/t` *(or `$/FEU`)* | Record benchmark index + **month/year** | `[REF-XX]` |
| **Marine Cargo Insurance** | `[TBD — e.g., 0.1–0.5%]` | `% of cargo value` | Required for CIF; optional for FOB | `[REF-XX]` |
| **FX Exchange Rate** | `[TBD CAD/USD]` | `CAD per USD` | Date stamped `[YYYY-MM-DD]` | `[REF-XX]` |

### 7.4 Incoterms Cost & Risk Boundary Matrix
| Cost Component | EXW (Plant Gate) | FOB (BC Export Port) | CIF (Dest. Port) |
| :--- | :---: | :---: | :---: |
| Production + Passivation + Packaging | Seller | Seller | Seller |
| Inland Haul & Port Export Customs/Loading | Buyer | Seller | Seller |
| Ocean Freight & Marine Insurance | Buyer | Buyer | Seller |
| Import Customs & Dest. Port Unloading | Buyer | Buyer | Buyer |
| **Risk Transfer Point** | Plant Gate | On Board Vessel | On Board Vessel *(cost to dest.)* |

---

## 8. Cradle-to-Port LCA & Carbon Pricing Basis

| Item | Value / Placeholder | Units | Fossil vs. Biogenic | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Functional Unit** | `1.0 t Fixed Carbon delivered CIF [Dest. Port]` | `t FC` | Basis for petcoke comparison | Basis |
| **System Boundary** | `Cradle-to-Destination-Port` | — | Incl. upstream residue allocation → sea freight | Basis |
| **Sawmill Residue Allocation** | `[Cut-off / Economic / Mass]` | — | State explicitly (big sensitivity!) | `[REF-XX]` |
| **Grid Electricity EF** | `[TBD]` | `kg CO₂e / kWh` | Fossil/grid (verify latest official utility/gov EF) | `[REF-XX]` |
| **Natural Gas / Backup Fuel EF** | `[TBD]` | `kg CO₂e / GJ` | Fossil | `[REF-XX]` |
| **Acid & Neutralizer Reagent EFs** | `[TBD]` | `kg CO₂e / kg chem` | Fossil (upstream manufacturing) | `[REF-XX]` |
| **Binder EF** | `[TBD]` | `kg CO₂e / kg` | Split fossil vs. biogenic | `[REF-XX]` |
| **Heavy Truck Diesel EF** | `[TBD]` | `kg CO₂e / (t·km)` | Fossil | `[REF-XX]` |
| **Rail Freight EF** | `[TBD]` | `kg CO₂e / (t·km)` | Fossil | `[REF-XX]` |
| **Container / Bulk Ocean Ship EF** | `[TBD]` | `kg CO₂e / (t·km)` | Fossil (note ship fuel / IMO rules) | `[REF-XX]` |
| **Petcoke Cradle-to-Port EF (incl. oxidation)** | `[TBD]` | `kg CO₂e / t FC` | Fossil (check `3.67 t CO₂ / t C` at SAF!) | `[REF-XX]` |
| **Biocarbon Oxidation at SAF** | `0` fossil / `[track biogenic separately!]` | `kg CO₂ / t FC` | **Biogenic — report both ways for transparency** | Basis |
| **Carbon Price (Jurisdiction & Scenario)** | `[TBD — Low / Base / High]` | `$/t CO₂e` | Check current applicable BC/federal policy year | `[REF-XX]` |

---

## 9. Process Safety, Dust & Maritime Regulatory Standards Checklist

*(Verify exact **current edition/revision year** of each standard in Week 6 before citing in the executive brief.)*

| Hazard Area | Relevant Standard / Code to Check | Key Verification Question | Status |
| :--- | :--- | :--- | :---: |
| **Combustible Wood & Biocarbon Dust** | `[NFPA applicable combustible dust standard — verify current ed.]` | Dust Kst / Pmax, MIE, hazardous area classification, explosion venting | `[ ]` |
| **Spontaneous Heating / Self-Combustion** | `[UN Manual of Tests & Criteria, Test N.4 — verify current ed.]` | Does briquetted/passivated biocarbon trigger Class 4.2? | `[ ]` |
| **Maritime Solid Bulk / Container Rules** | `[IMO IMSBC Code & IMDG Code — verify current amendment & BCSN]` | Exact Group classification, charcoal/carbon entry, ventilation & O₂ monitoring | `[ ]` |
| **CO / Syngas Toxicity & Flammability** | `[Applicable OHS/OSHA/WorkSafeBC limits & API relief std.]` | Gas detection setpoints, purge interlocks, flare/relief sizing | `[ ]` |
| **Acid & Chemical Handling (Leaching)** | `[WHMIS / GHS SDS; secondary containment code]` | Bund volume, fume scrubbing, corrosion-resistant piping | `[ ]` |
| **Off-Gassing in Enclosed Silos / Holds** | `[IMO/BC workplace confined-space rules]` | CO accumulation & O₂ depletion entry rules | `[ ]` |

---

## 10. Economic Basis & Sensitivity Ranges (Feeds Week 5 TEA)

### 10.1 Financial Basis
| Parameter | Value / Placeholder | Units | Notes | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Cost-Index Basis (CEPCI)** | `[TBD year & value]` | Index | State base year for equipment correlations | `[REF-XX]` |
| **Lang / Module Factor Method** | `[e.g., Towler & Sinnott / Turton]` | — | Record Class 4 / Class 5 estimate accuracy range | `[REF-XX]` |
| **Discount Rate / WACC** | `[TBD — e.g., 8–10%]` | `%` | Real vs. nominal stated explicitly | Basis |
| **Corporate Tax Rate** | `[TBD — verify BC + Federal corp rate]` | `%` | Check current year rate | `[REF-XX]` |
| **Depreciation Schedule** | `[e.g., Straight-line or MACRS/CCA class]` | `yr` | State Canada CCA class if used | `[REF-XX]` |
| **Working Capital** | `[TBD — e.g., 30–60]` | `days` | Accounts receivable + port inventory | Basis |
| **Operating Labour** | `[TBD FTEs × $/hr loaded]` | `$/yr` | Shifts across 24/7 kiln ops | Basis |
| **Maintenance & Insurance** | `[TBD — e.g., 3–5% of FCI]` | `%/yr` | Standard ChemE heuristic | `[REF-XX]` |

### 10.2 Sensitivity Tornado Bounds *(One-at-a-Time)*
| Variable | Low Case | Base Case | High Case | Units | Primary Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wood Residue Delivered Price** | `[TBD]` | `[TBD]` | `[TBD]` | `$/dry t` | OPEX / MSP |
| **Pyrolysis Char Yield** | `[TBD]` | `[TBD]` | `[TBD]` | `wt% db` | Wood feed & revenue |
| **Acid / Chemical Cost** | `[TBD]` | `[TBD]` | `[TBD]` | `$/t char` | OPEX |
| **Electricity Tariff** | `[TBD]` | `[TBD]` | `[TBD]` | `$/kWh` | OPEX |
| **Ocean Freight Rate** | `[TBD]` | `[TBD]` | `[TBD]` | `$/t` | CIF Landed Cost |
| **Carbon Price** | `[TBD]` | `[TBD]` | `[TBD]` | `$/t CO₂e` | Parity vs. petcoke |
| **Biocarbon Selling Price** | `[TBD]` | `[TBD]` | `[TBD]` | `$/t CIF` | NPV / IRR |
| **CAPEX Multiplier** | `0.70×` | `1.00×` | `1.30×` | factor | NPV / IRR |

---

## 11. Literature Citation & Assumption Log

| ID | Author / Org | Year | Title / Journal / Standard | Key Data Extracted | Confidence (`H/M/L`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[REF-02a]` | `Canadian Wood` | `2023` | `Document` | `BC lumber grades and species` | `H` |
| `[REF-02b]` | `Moisture content in wood chips: Implications for kraft pulping` | `2024` | `Article` | `Moisture and bark content in wood chips` | `M` |
| `[REF-02c]` | `X. He, A. K. Lau, S. Sokhansanj, C. J. Lim, X. T. Bi, and S. Melin` | `2014` | `Article` | `Initial moisture content of DF chips` | `M` |
| `[REF-02d]` | `H. E. Prokkola, M. Kuokkanen, T. Kuokkanen, and U. Lassi` | `2014` | `Article` | `Moisture content of biomass feedstock after drying` | `M` |
| `[REF-02e]` | `Weyerhaeuser company` | `1979` | `Article` | `Bulk density (loose) of Douglas fir` | `M` |
| `[REF-02f]` | `Kaisirui` | `2026` | `Website` | `Wood chip sizing` | `L` |
| `[REF-02g]` | `L. E. Hasburgh and C. R. Boardman` | `2023` | `Article` | `DF chips heat capacity during pyrolysis` | `M` |
| `[REF-02h]` | `Phyllis2` | `1998 & 1989` | `Database` | `Douglas fir proximate and ultimate analysis (mixed with #231 and #1244)` | `H` |
| `[REF-03]` | `[TBD]` | `[YYYY]` | `[Paper / Report]` | `[e.g., Acid-leaching B/P/Fe/Al removal]` | `[H/M/L]` |
| `[REF-04]` | `[TBD]` | `[YYYY]` | `[Supplier / MG-Si paper]` | `[e.g., MG-Si grade specs & petcoke baseline]` | `[H/M/L]` |
| `[REF-05]` | `[TBD]` | `[YYYY]` | `[Port / Freight / Gov EF doc]` | `[e.g., Rail/ocean freight & CO₂e factors]` | `[H/M/L]` |
| `[REF-06]` | `[TBD]` | `[YYYY]` | `[ChemE design text]` | `[e.g., Equipment costing correlations]` | `[H/M/L]` |

---

## 12. Week 1 Freeze Sign-Off Checklist
- [ ] All `[TBD]` fields in Sections 1–5 populated or assigned explicit engineering estimates with a `[REF-XX]` ID.
- [ ] Proximate analysis, ultimate analysis, pyrolysis yields, and syngas composition each sum to **100.0%**.
- [ ] Every percentage explicitly marked as `wb`, `db`, `daf`, or `vol%`.
- [ ] Critical impurity targets (`B`, `P`, `Fe`, `Al`, `Ti`, `Ca`, `K`, `Ash`) defined for **one** explicitly named MG-Si grade.
- [ ] `Low`-confidence assumptions flagged so they appear automatically in Section 10.2 sensitivity bounds.
- [ ] Document version bumped to `v1.0 — Frozen` and committed to GitHub.