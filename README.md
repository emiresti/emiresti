<div align="center">

# Hi, I'm Muhammed Emir Esti 🧬📊💻

**Molecular Biology & Genetics × Computer Programming → Biostatistics & Bioinformatics**

Building original, open-source computational biology & biostatistics laboratories from scratch at the intersection of **multi-cohort omics & survival biostatistics**, **causal inference**, **protein allostery**, **computational drug discovery**, **RNA kinetics**, **CRISPR genomics**, **DNA data storage**, and **microscopy computer vision**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammed_Emir_Esti-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammed-emir-esti-06371a300)
[![GitHub](https://img.shields.io/badge/GitHub-emiresti-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emiresti)
[![Live Labs](https://img.shields.io/badge/Live_Browser_Labs-12_Deployed-10B981?style=for-the-badge&logo=githubpages&logoColor=white)](#-flagship-open-source-bioinformatics--biostatistics-suite)
[![Automated Tests](https://img.shields.io/badge/Verified_Unit_Tests-138%2B_Passing-0EA5E9?style=for-the-badge&logo=githubactions&logoColor=white)](#-flagship-open-source-bioinformatics--biostatistics-suite)

</div>

---

## 🔬 About Me

- 🎓 Dual academic background in **Molecular Biology & Genetics** (B.Sc.) and **Computer Programming** (A.Sc.).
- 📊 Specializing in **Biostatistics & Clinical Survival Modeling**, **Transcriptomics & Precision Oncology**, **Biophysical Simulation**, and **Scientific Software Engineering**.
- 🛠️ Every flagship project is engineered from first principles (zero black-box shortcuts, exact linear algebra / numerical optimization, CI-verified unit tests) and ships with a Python API, CLI, and a **live browser-based interactive laboratory** (Pyodide WebAssembly, WebGL, or Static Precomputed Analytics).

---

## 🚀 Flagship Open-Source Bioinformatics & Biostatistics Suite

> **All 12 Interactive Web Laboratories are Live on GitHub Pages — Zero Install Required!**

### 📊 Biostatistics, Precision Oncology & Causal Inference

| Project | Live Web Lab | Domain | Scientific & Engineering Highlights | CI |
|---|---|---|---|---|
| **[OncoStat-Omics](https://github.com/emiresti/oncostat-omics)** | [▶ Live Demo](https://emiresti.github.io/oncostat-omics/) | Multi-Cohort Omics & Clinical Biostatistics | **End-to-end Precision Oncology Biomarker Platform**: **DESeq2 median-of-ratios + Empirical Bayes moderated-t** differential expression, **Parametric Empirical Bayes ComBat** batch correction (`65.6% → 1.3%` batch PC1 variance), **Pre-Ranked GSEA & ORA**, **Elastic-Net Cox PH + Nested 5-Fold CV**, **IPCW Time-Dependent ROC**, **Decision Curve Analysis**, and **clinical PDF/CSV export** (*NSCLC Anti-PD-1* & *TNBC*). | [![CI](https://github.com/emiresti/oncostat-omics/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/oncostat-omics/actions/workflows/ci.yml) |
| **[CausalSurv](https://github.com/emiresti/causalsurv)** | [▶ Live Demo](https://emiresti.github.io/causalsurv/) | Clinical Survival & Causal Inference | **Exact Kaplan-Meier / Greenwood 95% CI / RMST / Newton-Raphson Cox PH** + Forest Plot, **Propensity-Score IPTW Causal Auditor** (Simpson's Paradox reversal, Love Plot & **VanderWeele E-Value**), **Bayesian Thompson Adaptive Clinical Trials** (O'Brien-Fleming) & **BH-FDR / Simonsohn P-Curve Forensics**. | [![CI](https://github.com/emiresti/causalsurv/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/causalsurv/actions/workflows/ci.yml) |

### 🧪 Structural Biology, Biophysics & Drug Discovery

| Project | Live Web Lab | Domain | Scientific & Engineering Highlights | CI |
|---|---|---|---|---|
| **[AlloPulse](https://github.com/emiresti/allopulse)** | [▶ Live Demo](https://emiresti.github.io/allopulse/) | Protein Allostery & Biophysics | **Exact Cholesky GNM ($\Gamma^+$)** + experimental **X-ray B-factor validation**, **Atilgan-Bahar Perturbation Response Scanning (PRS)**, **Sethi-Luthey-Schulten 3D allosteric pathways** (`3Dmol.js` glowing signal tubes), **DCCM heatmaps**, cryptic control-site discovery & **resistance mutation rewiring** (*KRAS*, *EGFR*, *Mpro*, live RCSB/AlphaFold). | [![CI](https://github.com/emiresti/allopulse/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/allopulse/actions/workflows/ci.yml) |
| **[PocketCraft](https://github.com/emiresti/pocketcraft)** | [▶ Live Demo](https://emiresti.github.io/pocketcraft/) | Structural Drug Discovery & ADMET | **14-ray 3D protein binding-pocket finder** (live **RCSB PDB** & **AlphaFold DB** + `3Dmol.js` WebGL alpha-spheres), **virtual FDA & live PubChem drug-repurposing screener** ($\Delta G_{\text{bind}}, K_i$), pure-Python **SMILES ADMET / QED / PAINS / BOILED-Egg** engine & **bioisostere lead optimizer**. | [![CI](https://github.com/emiresti/pocketcraft/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/pocketcraft/actions/workflows/ci.yml) |
| **[PeptiForge](https://github.com/emiresti/peptiforge)** | [▶ Live Demo](https://emiresti.github.io/peptiforge/) | De-Novo Peptide Design | **NSGA-II multi-objective evolutionary arena** for de-novo antimicrobial peptides maximizing potency, low hemolysis & protease stability with live **Schiffer-Edmundson $\alpha$-helical wheel** and Eisenberg $\mu_H$ vectors. | [![CI](https://github.com/emiresti/peptiforge/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/peptiforge/actions/workflows/ci.yml) |
| **[ProteinScope](https://github.com/emiresti/proteinscope)** | [▶ Live Demo](https://emiresti.github.io/proteinscope/) | Structural Bioinformatics | Browser-based **3D protein structure viewer** (`3Dmol.js` + RCSB PDB + UniProt) with from-scratch MW, isoelectric point ($pI$), net charge, and GRAVY hydropathy calculators. | WebGL / Static |

### 🧬 Genomics, RNA Kinetics & Synthetic Biology

| Project | Live Web Lab | Domain | Scientific & Engineering Highlights | CI |
|---|---|---|---|---|
| **[RiboFlow v2.0](https://github.com/emiresti/riboflow)** | [▶ Live Demo](https://emiresti.github.io/riboflow/) | Translation Biophysics & mRNA SynBio | **Turner 5' mRNA hairpin ($\Delta G$) folder & melter** coupled to exact **$\ell$-TASEP ribosome traffic**, **exit-tunnel (+K/R) electrostatic drag**, **mRNA vaccine Uridine-depletion ($m^1\Psi$)**, cloning-site scrubbing, **TASEP phase diagram ($\alpha$ sweep)** & live NCBI RefSeq import. | [![CI](https://github.com/emiresti/riboflow/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/riboflow/actions/workflows/ci.yml) |
| **[GeneIDE](https://github.com/emiresti/geneide)** | [▶ Live Demo](https://emiresti.github.io/geneide/) | Pre-mRNA Splicing & Clinical Genetics | Treats eukaryotic splicing like a **software compiler & debugger**: PWM 5'/3' splice-site & branch-point scorer, cryptic splice / exon-skipping predictor (*HBB*, *DMD*, *BRCA1*), **50–55 nt EJC NMD rule** & proteome Git-Diff. | [![CI](https://github.com/emiresti/geneide/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/geneide/actions/workflows/ci.yml) |
| **[CrisprGuard](https://github.com/emiresti/crisprguard)** | [▶ Live Demo](https://emiresti.github.io/crisprguard/) | Genome Editing (CRISPR) | **SpCas9 (`NGG`) & LbCas12a (`TTTV`)** guide RNA designer with PAM-proximal seed-weighted **CFD off-target kinetics** (`rG:dT` wobble-aware) and **Bae MMEJ microhomology** out-of-frame knockout prediction. | [![CI](https://github.com/emiresti/crisprguard/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/crisprguard/actions/workflows/ci.yml) |
| **[HelixFS](https://github.com/emiresti/helixfs)** | [▶ Live Demo](https://emiresti.github.io/helixfs/) | DNA Data Storage & SynBio | **Goldman rotating base-3** homopolymer-free DNA codec + **GF(2) XOR fountain erasure coding** + wet-lab QC (GC/hairpin/enzyme filter) + **Arrhenius aging** & Illumina/Nanopore MSA error recovery simulator. | [![CI](https://github.com/emiresti/helixfs/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/helixfs/actions/workflows/ci.yml) |
| **[GenomLab (`genom-analiz-araci`)](https://github.com/emiresti/genom-analiz-araci)** | [▶ Live Demo](https://emiresti.github.io/genom-analiz-araci/) | Cloning & Sequence Genomics | Live **NCBI Entrez** sequence fetcher, sliding **GC / GC-Skew & CpG islands**, **6-frame ORF map**, **14-enzyme circular plasmid map & UV virtual agarose gel**, and **PCR cloning primer designer** (Pyodide WASM + CLI/Streamlit). | [![CI](https://github.com/emiresti/genom-analiz-araci/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/genom-analiz-araci/actions/workflows/ci.yml) |

### 🔬 Bioimage Computer Vision

| Project | Live Web Lab | Domain | Scientific & Engineering Highlights | CI |
|---|---|---|---|---|
| **[Cell-Morphology-Analyzer](https://github.com/emiresti/Cell-Morphology-Analyzer)** | [▶ Live Demo](https://emiresti.github.io/Cell-Morphology-Analyzer/) | Bioimage Computer Vision | Multi-channel **GFP / DAPI / RFP fluorescence** & brightfield segmentation with **distance-transform watershed**, live heatmap & split slider, click-to-inspect cell morphometrics, **batch multi-image CSV/PDF**, plus OpenCV/Streamlit/CLI pipeline. | [![CI](https://github.com/emiresti/Cell-Morphology-Analyzer/actions/workflows/ci.yml/badge.svg)](https://github.com/emiresti/Cell-Morphology-Analyzer/actions/workflows/ci.yml) |

---

## 🧰 Technical & Scientific Toolkit

**Languages & Engineering:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![WebAssembly](https://img.shields.io/badge/Pyodide_WASM-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Biostatistics & Computational Biology Algorithms:**
`Empirical Bayes RNA-Seq (DESeq2 / limma-style Moderated-t)` · `ComBat Batch Correction` · `Pre-Ranked GSEA & Pathway ORA` · `Elastic-Net Cox PH & Nested CV` · `IPCW Time-Dependent ROC & Decision Curve Analysis` · `Survival Analysis (KM / Cox PH / RMST)` · `Causal Inference (IPTW / Love Plot / VanderWeele E-Value)` · `Bayesian Adaptive Clinical Trials` · `BH-FDR & P-Curve Forensics` · `Protein Allostery (GNM / PRS / DCCM)` · `3D Binding-Pocket Geometry` · `Virtual Drug Screening & ADMET (BOILED-Egg/QED)` · `ℓ-TASEP Ribosome Kinetics` · `Splice-Site PWMs & NMD` · `CRISPR CFD & MMEJ` · `NSGA-II Evolutionary Optimization` · `DNA Coding Theory (GF(2) / MSA)` · `OpenCV Microscopy` · `3Dmol.js` · `NCBI Entrez` · `RCSB PDB` · `AlphaFold DB` · `PubChem`

---

<div align="center">
  <sub>Open to biostatistics, bioinformatics, and computational biology opportunities, research collaborations, and scientific Python engineering roles.</sub>
</div>
