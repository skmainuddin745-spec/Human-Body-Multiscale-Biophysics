<div align="center">

# 🧬 Human Body — Multiscale Biophysics & Atomic Physiology Simulator

### *Zoom Continuously Across 10 Orders of Magnitude (`1.75 m → 2.35 Å`): From 931 Dissectable Human Anatomical Structures Down Through Living Tissues, True-Density Crowded Cells, and `89,567` Experimental PDB Heavy Atoms — Coupled Live to Whole-Body Physiology, Pharmacology & Toxicology.*

[![Launch Restricted Web Preview](https://img.shields.io/badge/%E2%96%B6%EF%B8%8F%20Launch%20Restricted%20Preview-3%2F11%20Pathways%20%C2%B7%203%2F18%20PDBs-00C853?style=for-the-badge&logo=googlechrome&logoColor=white)](https://skmainuddin745-spec.github.io/Human-Body-Multiscale-Biophysics/)
[![Scale Span](https://img.shields.io/badge/Scale%20Ladder-1.75%20m%20%E2%86%92%202.35%20%C3%85%20(10%20Orders)-00ACC1?style=for-the-badge)](#10-orders-of-magnitude-visual-walkthrough)
[![Scenes](https://img.shields.io/badge/Verified%203D%20Scenes-58%2F58%20Self--Checked-2E7D32?style=for-the-badge)](#verification--scientific-audit)
[![PDB Atoms](https://img.shields.io/badge/Experimental%20PDBs-18%20Structures%20%7C%2089%2C567%20Atoms-7B1FA2?style=for-the-badge)](#experimental-rcsb-pdb-structural-backbone-89567-heavy-atoms)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved%20%7C%20Private%20Core-B71C1C?style=for-the-badge)](LICENSE)

<br>

![Multiscale Human Body Biophysics Hero Showcase](docs/screenshots/00_multiscale_hero_showcase.jpg)

*Four stops along a single continuous scale ladder: Whole-body 931-structure atlas (`1.75 m`) • Dual-leaflet erythrocyte bilayer & spectrin cytoskeleton (`5 nm`, `254,965` spheres) • Cholinergic synapse at real receptor density (`20 nm`, `~10,000/µm²`) • Packed haemoglobin `2DN2` inside a red blood cell (`330 g/L`, `5,324` tetramers).*

</div>

---

> 🔒 **Public Showcase & Private Core Architecture:** Explore the **restricted interactive preview** live at **[https://skmainuddin745-spec.github.io/Human-Body-Multiscale-Biophysics/](https://skmainuddin745-spec.github.io/Human-Body-Multiscale-Biophysics/)** (domain-locked, minified WebGL2 preview enabling 3/11 pathways & 3/18 PDB structures). To protect original intellectual property against unauthorized copying and automated AI scraping, the remaining 8 organ-to-atom pathways, 14 experimental PDB coordinate banks, 18 drugs, 12 toxicological agents, 47 pharmacogenomic genes, 23 national clinical cohorts, Virtual Trials engine, and complete readable source code (`12,429` lines across `27` modules, Python mmCIF packing pipelines, and test harnesses) are physically omitted from the public build and maintained exclusively in `Human-Body-Multiscale-Biophysics-Private` with its cryptographic Root SHA-256 provenance sealed in [`NOTICE`](NOTICE). Verified **Biophysics / Computational Chemistry faculty, PhD admissions committees, and employers** may request private code review via [`ACCESS_REQUEST.md`](ACCESS_REQUEST.md) or `sk.mainuddin745@gmail.com`.

---

## 🔬 Why This Was Built — Biophysics Without Cartoon Approximations

Most anatomical viewers stop at glossy organ meshes, and most molecular viewers isolate a single protein in an empty black vacuum. **Human Body — Multiscale Biophysics Simulator** bridges both worlds in real time inside a WebGL2 analytical sphere-impostor engine:

1. **Continuous 10-Order-of-Magnitude Scale Ladder (`1.75 m` → `2.35 Å`):** Peel **14 organ systems** (`931` anatomical meshes) with Sagittal, Coronal, and Axial cross-sections, then dive seamlessly along curated organ-to-atom pathways (`Heart → Sarcomere`, `Lung → Haemoglobin`, `Bone → Collagen & Mineral`, `Brain → Glucose`, `Donepezil → Synapse → AChE 4EY7`, `Gene → Protein`, `Ear → Mechanotransduction Channel`, `Kidney`, `Nerve`).
2. **True Physiological Macromolecular Crowding — Zero Cartoon Spacing:** Every cellular and mesoscale scene is built at its experimentally measured density and explicitly displays the concentration it drew alongside published literature ranges:
   - **Cytosol:** **`320 g/L`** (`24%` molecular volume fraction vs. measured `300–400 g/L`, `7,118` macromolecules)
   - **Erythrocyte Interior:** **`330 g/L` (`5.1 mM`)** haemoglobin (`5,324` `2DN2` tetramers, `27%` volume fraction, MCH `29 pg`)
   - **Cholinergic Synapse:** **`~10,000 receptors/µm²`** across a `20 nm` synaptic cleft (`162,948–189,940` spheres)
   - **Erythrocyte Membrane:** `5 nm` phospholipid bilayer coupled to `50` spectrin tetramers, `23` junctional complexes, and `697` Band-3 dimers (`254,965` spheres)
3. **Real Experimental Crystallography & Cryo-EM (`18` PDB Structures, `89,567` Heavy Atoms):** Atomic views render genuine RCSB Protein Data Bank heavy-atom coordinates quantized to `0.01 Å` precision—never stylized placeholder spheres.
4. **Live Coupled Physiology, Clinical PK/PD, Pharmacogenomics & Toxicology:** Adjust patient age, sex, body mass, altitude, fitness, kidney function (eGFR), **26 national clinical reference cohorts**, and **CYP2D6 metabolizer phenotype**; administer **21 licensed drugs** (with **7 drug–drug interactions**) or **13 toxicological agents** (e.g., Donepezil, organophosphates, cyanide, tetrodotoxin, CO) and watch real-time **Circulation**, **Gas Exchange**, **Acid–Base**, **Renal/Metabolic**, and **Atomic Active-Site Inhibition** respond dynamically—plus run **Virtual Population Clinical Trials**, dose individualization, and renal-impairment ladders.
5. **Custom WebGL2 Analytical Sphere-Impostor Renderer:** Draws up to `250,000+` analytical spheres per scene with GGX specular shading, procedural world-space surface-gradient bump & organic subsurface scattering, screen-space ambient occlusion (SSAO), depth-of-field defocus, bloom, volumetric haze, and a **Raw** diagnostic toggle that strips all post-processing so geometry can be audited directly.

---

## ▶️ Launch Restricted Interactive Web Preview (3/11 Pathways · 3/18 PDBs)

**[🚀 Open Restricted Multiscale Biophysics Preview →](https://skmainuddin745-spec.github.io/Human-Body-Multiscale-Biophysics/)**

- **Requires only a WebGL2 browser** (Chrome, Edge, Firefox, or Safari — ~5.5 MB preview bundle, runs 100% client-side with zero telemetry).
- **Enabled in Preview:**
  1. Explore **3 active multi-scale pathways** (`Whole body`, `Donepezil → AChE 4EY7`, and `Lung → haemoglobin 2DN1/2DN2`), **3 sample drugs** (`metoprolol`, `adrenaline`, `insulin-aspart`), **Donepezil toxicology**, and **3 demographic cohorts** (`US`, `GB`, `BD`).
  2. Open **Render → Run self-check** to verify all active preview scenes live, or toggle **Raw** to inspect pure sphere-impostor geometry.
  3. The remaining **8 pathways**, **14 PDB atomic coordinate packs**, **18 drugs**, **12 poisons**, **47 genes**, **23 national cohorts**, and **Virtual Trials (`Apply` / `Learn` / `Session`)** are physically stripped from the public bundle and available to verified reviewers via [`ACCESS_REQUEST.md`](ACCESS_REQUEST.md).

---

## 🔭 10 Orders of Magnitude — Visual Walkthrough

### 1. Whole-Body Dissectable Atlas (`1.75 m` · `931` Anatomical Structures · Live Physiology)
![Whole Body Atlas and Live Physiology](docs/screenshots/01_whole_body_atlas.jpg)
*14 independently peelable systems (Skin, Muscle, Cartilage, Bone, Brain & Nerves, Heart, Arteries, Veins, Lungs, Digestive, Glands, Kidney & Urinary, Reproductive, Eye), Sagittal/Coronal/Axial clipping planes, coupled live to Circulation (`71 bpm`, `116/78 mmHg`, `5.26 L/min`), Gas Exchange (`SaO₂ 96.7%`), and Metabolic/Renal (`eGFR 107 mL/min/1.73 m²`) telemetry.*

---

### 2. Organ-to-Tissue Architecture (`1.40 cm` → `190 µm`)

| Solid Trabecular Bone Lattice (`1.40 cm`) & 58/58 Self-Check | Hexagonal Liver Lobule (`~1 mm` · `253,467` Spheres) |
| :---: | :---: |
| ![Trabecular Bone Lattice and 58-Scene Self-Check](docs/screenshots/02_trabecular_bone_selfcheck.jpg) | ![Hexagonal Liver Lobule Plates](docs/screenshots/03_liver_lobule_plates.jpg) |
| *`3,647` solid rod-and-plate trabecular struts (`891` nodes, `0.190 g/cm³`, `11%` BV/TV, `130 µm` thickness). Right panel shows the live **`✓ all 58 scenes build, draw, report sound figures`** self-check verdict.* | *`12,768` hepatocytes arranged into `42` one-cell-thick plates around a central vein and `168` sinusoidal segments—built as true plates and hollow vessels rather than solid blocks.* |

| Working Myocardium (`190 µm` · `56,665` Spheres) | Osteocyte Canaliculus (`250–300 nm` · `70,000` Spheres) |
| :---: | :---: |
| ![Working Myocardium Packed](docs/screenshots/04_working_myocardium.jpg) | ![Osteocyte Canaliculus](docs/screenshots/05_bone_canaliculus.jpg) |
| *`109` closely packed cardiac myocytes, `3,123 /mm²` capillary density (measured `3,000–4,000`), `1,417` erythrocytes, and `8,624` mitochondria visible in cut fibres alongside live ECG & cardiac output.* | *`250–300 nm` bone canaliculus enclosing a `~100 nm` osteocyte dendritic process with `~80 nm` pericellular gap and `1,500` mechanosensing tethering fibres under `800 µε` physiological strain.* |

---

### 3. Nanoscale Ultrastructure & Macromolecular Crowding (`67 nm` → `5 nm`)

| Mineralised Collagen Fibril (`67 nm` D-Period · `95,400` Spheres) | Erythrocyte Membrane & Spectrin Cytoskeleton (`5 nm` · `254,965` Spheres) |
| :---: | :---: |
| ![Mineralised Collagen Fibril](docs/screenshots/06_mineralised_collagen.jpg) | ![Red Blood Cell Membrane and Spectrin Cytoskeleton](docs/screenshots/07_rbc_membrane_spectrin.jpg) |
| *Staggered `300 nm × 1.5 nm` tropocollagen triple helices forming the classic `67 nm` D-period and `40 nm` gap zones nucleated with `810` hydroxyapatite mineral platelets under `800 µε` strain.* | *Both leaflets of the `5 nm` erythrocyte phospholipid bilayer anchored to `697` Band-3 dimers, `23` junctional complexes, and `50` flexible spectrin tetramers (`~100,000` per red cell).* |

| Crowded Intracellular Cytosol (`166 nm` · `320 g/L`) | Inside an Erythrocyte: Packed Haemoglobin `2DN2` (`330 g/L`) |
| :---: | :---: |
| ![Crowded Cytosol at 320 g/L](docs/screenshots/08_crowded_cytosol.jpg) | ![Packed Haemoglobin 2DN2 Inside Erythrocyte](docs/screenshots/09_packed_haemoglobin_2dn2.jpg) |
| *`7,118` macromolecules (`23,825` coarse-grained spheres) packed to `320 g/L` (`24%` volume fraction vs. measured `20–40%`), including ribosomes (`2.5 µM`) and live cytosolic glucose readout.* | *`5,324` haemoglobin α₂β₂ tetramers (`PDB 2DN2`) packed to `330 g/L` (`5.1 mM`, `27%` volume fraction, `270 × 10⁶` molecules/cell) reflecting live arterial `97.0%` O₂ saturation.* |

---

### 4. Neurotransmission & Atomic Structural Biology (`20 nm` → `2.35 Å`)

| Cholinergic Synapse at Real Density (`20 nm` Cleft · `162,948` Spheres) | Human Acetylcholinesterase (`PDB 4EY7` · `2.35 Å` Atomic Resolution) |
| :---: | :---: |
| ![Cholinergic Synapse at Real Density](docs/screenshots/10_cholinergic_synapse.jpg) | ![Human AChE PDB 4EY7 Atomic Resolution](docs/screenshots/11_ache_4ey7_atomic.jpg) |
| *Pre-synaptic vesicles poised across a `20 nm` synaptic cleft above post-synaptic nicotinic receptors packed at their measured biological density (`~10,000 /µm²`), directly coupled to Donepezil inhibition.* | *Experimental crystal structure `PDB 4EY7` (`2.35 Å`, `4,166` heavy atoms) rendered with space-filling / ball-and-stick / backbone / subunit views, atomic distance measurement, and live `% brain AChE inhibited`.* |

---

## 📊 Quantitative Biophysics Architecture & Verification Figures

### Figure 1 — 10-Order-of-Magnitude Scale Ladder & 18 Experimental RCSB PDB Structures
![Multiscale Biophysics Ladder and Experimental PDB Atlas](docs/figures/fig1_multiscale_biophysics_ladder.png)

### Figure 2 — Macromolecular Crowding Calibration & Automated PK/PD Validation (`ALL PASS`)
![Biophysical Crowding Calibration and PK/PD Allometry](docs/figures/fig2_biophysical_validation_dashboard.png)

### Multiscale Mathematical Coupling Architecture

```mermaid
flowchart LR
    subgraph Macro["Whole-Body Physiology & Clinical PK/PD"]
        SUB["Subject Covariates<br/>Age • Mass • Altitude • eGFR • 26 Cohorts • CYP2D6"]
        PK["21 Drugs & 7 DDI + 13 Toxins<br/>Allometric CL (b = 0.75) • Steady-State AUC"]
        ODE["Coupled Organ Physiology<br/>Circulation • Gas Exchange • Acid–Base • Renal"]
    end

    subgraph Meso["True-Density Tissue & Mesoscale Biophysics"]
        TIS["Hollow Vessels • Hepatocyte Plates<br/>Trabecular Struts • Myocardium • Canaliculi"]
        CRD["Macromolecular Crowding<br/>Cytosol 320 g/L • RBC Hb 330 g/L<br/>5 nm Bilayer + Spectrin • Synapse 10⁴/µm²"]
    end

    subgraph Atom["Experimental Structural Biology (RCSB PDB)"]
        PDB["18 Crystal & Cryo-EM Structures<br/>89,567 Heavy Atoms (0.01 Å Int16)<br/>4EY7 • 2DN1/2 • 1KX5 • 5KXI • 7USW • 1K4C"]
        GFX["WebGL2 Analytical Sphere Impostors<br/>GGX Shading • SSAO • DoF • Raw Audit Mode"]
    end

    SUB --> PK --> ODE
    ODE -- "SaO2, Glucose, AChE %, Strain" --> TIS
    ODE -- "Live Binding & Saturation" --> CRD
    TIS --> CRD --> PDB --> GFX
```

---

## ⚛️ Experimental RCSB PDB Structural Backbone (`89,567` Heavy Atoms)

All **18 atomic structures** are centroid-aligned and quantized to `0.01 Å` in 4-byte-aligned `Int16` binary blocks directly from experimental RCSB PDB mmCIF files:

| Structure | PDB ID | Biological Role & Pathway | Heavy Atoms | Resolution |
| :--- | :---: | :--- | :---: | :---: |
| **α4β2 Nicotinic AChR** | `5KXI` | Post-synaptic cholinergic ligand-gated ion channel | 14,800 | 3.94 Å |
| **Nucleosome Core Particle** | `1KX5` | Chromatin packaging (`Gene → Protein` pathway) | 13,625 | 1.94 Å |
| **Aquaporin-1 (AQP1)** | `1J4N` | Renal & red-cell transmembrane water channel | 7,660 | 2.20 Å |
| **TMC1 Hair-Cell Channel** | `7USW` | Inner-ear mechanoelectrical transduction (`Ear → Channel`) | 7,155 | 3.10 Å |
| **Prestin (SLC26A5)** | `7LGU` | Outer hair-cell electromotile motor protein | 5,743 | 2.30 Å |
| **AMPA Glutamate Receptor** | `3KG2` | Fast excitatory synaptic transmission | 5,627 | 3.60 Å |
| **Deoxy-Haemoglobin Tetramer** | `2DN2` | T-state erythrocyte O₂ transport (α₂β₂ tetramer + dimers) | 4,556 / 2,278 | 1.25 Å |
| **Oxy-Haemoglobin** | `2DN1` | R-state oxygenated haemoglobin (`Lung → Haemoglobin`) | 2,276 | 1.25 Å |
| **Torpedo AChE (+ Donepezil)** | `1EVE` | Classic anti-Alzheimer cholinesterase inhibitor complex | 4,324 | 2.50 Å |
| **Human AChE (+ Donepezil)** | `4EY7` | Human synaptic acetylcholinesterase target | 4,166 | 2.35 Å |
| **Cytochrome P450 3A4** | `4I4H` | Primary hepatic drug-metabolizing monooxygenase | 3,771 | 2.90 Å |
| **Cytochrome P450 2D6** | `4WNV` | Polymorphic drug-clearance enzyme (PM/NM/UM scaling) | 3,747 | 2.35 Å |
| **GLUT3 Glucose Transporter** | `4ZWC` | Neuronal glucose uptake (`Brain → Glucose`) | 3,643 | 2.60 Å |
| **GLUT1 Glucose Transporter** | `4PYP` | Blood–brain barrier & erythrocyte glucose transporter | 3,490 | 3.17 Å |
| **KcsA Potassium Channel** | `1K4C` | Selectivity filter & neuronal repolarization | 1,616 | 2.00 Å |
| **Collagen Triple Helix** | `1CGD` | Bone & connective-tissue fibrous scaffold | 604 | 1.85 Å |
| **B-Form DNA Duplex** | `1BNA` | Classic Dickerson–Drew dodecamer double helix | 486 | 1.90 Å |

---

## 💊 Coupled Physiology, Pharmacology & Toxicology Engine

- **Physiological Subsystems:** Circulation (cardiac output, stroke volume, blood pressure, systemic vascular resistance), Pulmonary Gas Exchange & Acid–Base (`SaO₂`, `PaO₂/PaCO₂`, minute ventilation, `O₂` delivery, lactate/pH), Metabolic & Renal (`eGFR`, glucose, insulin, brain glucose, sodium/electrolytes).
- **21 Licensed Drugs + 7 Drug–Drug Interactions:** Beta-blockers (`metoprolol`, `atenolol`), CCBs (`verapamil`, `amlodipine`), ACEi/diuretics (`lisinopril`, `furosemide`, `spironolactone`), cardiac glycosides/catecholamines (`digoxin`, `adrenaline`, `noradrenaline`, `atropine`, `salbutamol`), opioids/antagonists/sedatives (`morphine`, `fentanyl`, `naloxone`, `midazolam`, `propofol`), metabolic & CNS agents (`insulin aspart`, `metformin`, `caffeine`, `paracetamol`).
- **13 Toxicological & Cholinergic Agents:** `donepezil`, `paraoxon` (organophosphate), `carbaryl` (carbamate), `cyanide`, `carbon monoxide`, `tetrodotoxin`, `digoxin`, `paraquat`, `methanol`, `ethylene glycol`, `α-amanitin`, `botulinum toxin A`, and `lead` (literature-backed with verified Crossref DOIs).
- **50 HGNC Pharmacogenomics & Target Genes + 26 National Reference Cohorts:** Covers `ACHE`, `BCHE`, `CYP2D6`, `CYP3A4`, `CYP3A5`, `ABCB1`, nicotinic/muscarinic receptor subunits, and population baselines across 26 countries (`AU`, `BD`, `BO`, `BR`, `CN`, `DE`, `EG`, `ES`, `ET`, `GB`, `ID`, `IN`, `JP`, `KE`, `KR`, `MX`, `NG`, `PE`, `PK`, `RU`, `SA`, `TH`, `TR`, `US`, `VN`, `ZA`).
- **Applied Clinical Tools (`Apply` Panel):** Monte Carlo **Virtual Population Clinical Trials**, individualised median-exposure **Dose Calculation**, and **Renal-Impairment Ladders**.

---

## ✅ Verification & Scientific Audit

Every layer of the engine is validated by automated mathematical harnesses and an in-app 58-scene runtime self-check:

| Verification Suite | Scope Checked | Verified Verdict |
| :--- | :--- | :---: |
| **`pk_test.js`** | Steady-state AUC vs. closed-form `F·Dose/CL`, CYP2D6 scaling (`PM 0.68×`, `UM 1.67×`), `0.75` allometric body-mass scaling (`CL(140kg)/CL(70kg) = 1.68179`) | ✅ **ALL PASS** |
| **`cohort_test.js`** | Virtual-trial RNG randomness (runs test `z = -0.29`), lag-1 autocorrelation (`-0.0136` / `0.0052`), and molecular volume-fraction density identity (`g/L == 1350 × VF`) | ✅ **ALL PASS** |
| **`meso_test.js`** | Mesoscale coarse-graining volume conservation (`bead/nominal = 1.00`), collision-free dense packing (`400/400` molecules down to `0.08 Å` gap) | ✅ **ALL PASS** |
| **`cluster_test.js`** | Coarse-grained hydrodynamic reach validated across all experimental PDB structures (`4EY7`, `2DN1`, `4PYP`, `5KXI`, `1KX5`, `4I4H`, `1K4C`) | ✅ **ALL PASS** |
| **In-App `Run self-check`** | Builds all 58 scenes, verifies zero silent stubs, zero `NaN`/`undefined` physiological metrics, and exact FOV scale-ladder alignment | ✅ **58 / 58 PASS** |

---

## 📂 Public Showcase Structure

```text
Human-Body-Multiscale-Biophysics/
├── docs/
│   ├── figures/               # Publication-grade 240-DPI scale ladder & validation figures
│   └── screenshots/           # 12 curated, chrome-free multiscale biophysics showcases
├── ACCESS_REQUEST.md          # Private Core review request instructions for faculty & employers
├── LICENSE                    # All-Rights-Reserved + EU DSM Art. 4(3) AI/TDM opt-out + PDB notices
├── NOTICE                     # Cryptographic Root SHA-256 provenance seal of Private Core
├── SECURITY.md                # Client-side security posture, medical disclaimer & IP policy
├── ai.txt                     # Standardized AI/ML training & scraping opt-out
├── robots.txt                 # AI crawler disallow directives
├── .well-known/tdmrep.json    # W3C TDM Reservation Protocol JSON
└── README.md
```

---

## 🛡️ Copyright, Medical Disclaimer & AI/TDM Protection

- **Original Work:** **© 2026 SK Mainuddin — All Rights Reserved.** Complete readable source code (`27` simulator modules, Python structural-biology build tools, RCSB mmCIF archive, and verification test harnesses) is safeguarded in `Human-Body-Multiscale-Biophysics-Private` (cryptographic Root SHA-256 sealed in [`NOTICE`](NOTICE)). Automated AI scraping, LLM training, and coding-agent replication are expressly prohibited via [`LICENSE`](LICENSE), [`ai.txt`](ai.txt), [`robots.txt`](robots.txt), and [`.well-known/tdmrep.json`](.well-known/tdmrep.json).
- **Third-Party Attribution:** Atomic structures derive from experimental RCSB Protein Data Bank depositions (`1KX5`, `1BNA`, `1J4N`, `4EY7`, `4ZWC`, `4PYP`, `2DN1`, `2DN2`, `7LGU`, `7USW`, `4WNV`, `4I4H`, `1CGD`, `5KXI`, `1K4C`, `3KG2`, `1EVE`); 3D rendering powered by Three.js (MIT License).
- **Disclaimer:** This simulator is an educational and research biophysics visualization platform. It is **not** a medical device and must not be used for clinical diagnosis or patient care decisions.
