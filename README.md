# Hi, I'm Christopher

**Junior Researcher @ [CIIAE](https://ciiae.org) – Cáceres, Spain**  
I build **open datasets**, **physics-informed machine learning**, **CFD solvers** and **simulation tools** for thermal energy storage and solar energy.

- 🔬 PhD in Mechanical Engineering (Anna University), with 23+ peer-reviewed publications and a utility model application in Spain (2026)
- 🗃️ Open data: curated, source-tracked datasets of **phase change, sensible and thermochemical storage materials**, ready for ML and CFD
- 🧠 Scientific ML: PINNs, GNNs, LSTMs, autoencoders, reduced-order models, LLMs/SLMs
- ⚡ HPC: MPI, OpenMP, CUDA, Linux clusters and job schedulers
- 🌊 CFD: custom OpenFOAM solvers, multiphase and phase-change flows, compressible aerodynamics
- 🎯 **Open to roles and collaborations in:** Scientific ML · AI/ML Engineering · CFD / Simulation · Energy Storage R&D

---

### Open source

- [**PCM Latent Storage Dataset**](https://github.com/christophersathya-bit/PCM_latent_storage_dataset) ![stars](https://img.shields.io/github/stars/christophersathya-bit/PCM_latent_storage_dataset?style=flat&label=stars&color=e3b341) - 916 solid–liquid phase change materials and 229 composites, each with its source and a quality flag. ML-ready and CFD-ready tables.
- [**SS-PCM Dataset**](https://github.com/christophersathya-bit/ss-pcm-dataset) ![stars](https://img.shields.io/github/stars/christophersathya-bit/ss-pcm-dataset?style=flat&label=stars&color=e3b341) - Solid–solid phase change materials: transition temperatures, latent heats and sources, with ML descriptors.
- [**Thermochemical Energy Storage Database**](https://github.com/christophersathya-bit/thermochemical-energy-storage-database) ![stars](https://img.shields.io/github/stars/christophersathya-bit/thermochemical-energy-storage-database?style=flat&label=stars&color=e3b341&cacheSeconds=3600) - 65 thermochemical storage materials and reactions, with classification, a 1D reactor model, an OpenFOAM packed-bed case and ML models.
- [**Sensible Heat Storage**](https://github.com/christophersathya-bit/sensible-heat-storage) ![stars](https://img.shields.io/github/stars/christophersathya-bit/sensible-heat-storage?style=flat&label=stars&color=e3b341) - 15 sensible-heat storage media from 0 to ~2000 °C, plus 3,000 synthetic storage cases.
- [**Computational Fluid Dynamics in Julia**](https://github.com/christophersathya-bit/Computational-Fluid-Dynamics-Julia) ![stars](https://img.shields.io/github/stars/christophersathya-bit/Computational-Fluid-Dynamics-Julia?style=flat&label=stars&color=e3b341) - Beginner-friendly CFD: finite differences to finite volume to 2D convection–diffusion, with theory, exercises and validated results.
- [**GPU Design in 3D**](https://github.com/christophersathya-bit/gpu-design-3d) ![stars](https://img.shields.io/github/stars/christophersathya-bit/gpu-design-3d?style=flat&label=stars&color=e3b341) - Verilog that builds a small GPU from logic gates to graphics, one block at a time, with a simulation test for every block and a small assembler.
- [**Blower / Pump Health Sensor**](https://github.com/christophersathya-bit/blower-health-sensor-open) ![stars](https://img.shields.io/github/stars/christophersathya-bit/blower-health-sensor-open?style=flat&label=stars&color=e3b341&cacheSeconds=3600) - Low-cost sensor (XIAO nRF52840 Sense) that learns how a blower or pump normally runs from vibration, sound and temperature, and reports a health score and the likely fault over Modbus RTU / RS-485, plus an ESP32 Wi-Fi gateway. GPL-3.0.
- [**AI Kernel Engineering**](https://github.com/christophersathya-bit/ai-kernel-engineering) ![stars](https://img.shields.io/github/stars/christophersathya-bit/ai-kernel-engineering?style=flat&label=stars&color=e3b341) - Code for GPU programming for AI: CUDA, Triton, PyTorch and C examples that check their own results.
- [**Climate, Carbon Markets and ESG with AI**](https://github.com/christophersathya-bit/climate-carbon-esg-ai) ![stars](https://img.shields.io/github/stars/christophersathya-bit/climate-carbon-esg-ai?style=flat&label=stars&color=e3b341&cacheSeconds=3600) - Python examples: NASA temperature data, CO2-equivalent, Scope 1/2/3 emissions, emission factors, BRSR reporting and checking AI answers, one file per topic.
- [**Autonomous CAD Engineering**](https://github.com/christophersathya-bit/autonomous-cad-engineering) ![stars](https://img.shields.io/github/stars/christophersathya-bit/autonomous-cad-engineering?style=flat&label=stars&color=e3b341&cacheSeconds=3600) - CAD parts as Python code for work with AI agents: build123d and FreeCAD examples that measure and check their own results, with STEP and STL files.
- [**GPT-2 from Scratch**](https://github.com/christophersathya-bit/GPT2_Model_Build) ![stars](https://img.shields.io/github/stars/christophersathya-bit/GPT2_Model_Build?style=flat&label=stars&color=e3b341) - A GPT-2 style transformer language model built from scratch in TensorFlow.

### Building

- **Matrika** *(private, in development)* - CAD-to-mesh simulation workbench: large and dirty STL/CAD import, automatic geometry repair, meshing to a quality standard and a guided seven-stage workflow.
- **Matrika Voice Notes** *(private, in development)* - Matrika add-on that turns speech from a Seeed XIAO nRF52840 Sense into text in ~99 languages, offline with Whisper, plus live sensor data from microcontroller boards.
- **Matrika TinyML** *(private, in development)* - Matrika add-on to record sensor gestures, train a small neural network and run it on the microcontroller itself.
- **Matrika Humanoid** *(private, in development)* - 1.7 m humanoid robot concept: 117 CAD parts designed in Matrika, MuJoCo simulation that balances, walks, runs and does careful hand work (titration, needle-in-gel, tool finding with its own camera), reinforcement learning against pushes, a local language-model planner with a safety check, and firmware for its 21 joints. Simulation only, not yet built.
- **Wireless RTD Sensor** *(private, in development)* - Wireless Pt1000 temperature sensor (XIAO nRF52840 + MAX31865, Bluetooth), with its firmware, a KiCad circuit board and a Matrika add-on.
- **Blower Health Sensor - AI analysis** *(private, in development)* - Repair-date estimate and plain-language advice from the sensor readings, with a dashboard for PC and phone. The sensor firmware and gateway are open source (above).
- **Pentraya Timetable** *(private, in development)* - Class and exam timetable scheduling software.
- **Reelforge** *(private, in development)* - Free AI film studio: a Rust + React app that runs open-source generative models on Kaggle's free GPUs.
- **PCM Enthalpy–Porosity Solver** *(private)* - 2D Julia solver for PCM melting and solidification with natural convection, validated against thermocouple measurements over a full heating–cooling cycle.
- **Solar Collector Ray Tracing** *(private)* - SolTrace Monte Carlo models of a parabolic-trough collector, comparing receiver sizes.
- **Industrial Automation with AI** *(private, access on request)* - Code from PLC programming to digital twins: CODESYS, Python and Matrika examples for control, predictive maintenance, machine vision and physics simulation.

💡 *Find a dataset useful? A ⭐ on the repo or an Issue with feedback helps a lot.*

---

### ✍️ Blogs

- [**Heat Storage Hub**](https://heatstoragehub.blogspot.com/) - Plain-language guides to thermal energy storage (sensible, phase change and thermochemical), with worked examples, calculators and charts built from the open datasets above.
- [**AI Through Comics**](https://scienceandmathematicmakeeasy.blogspot.com/) - Learn artificial intelligence and machine learning through friendly comics, with simple explanations and no scary maths.

---

### 🛠️ Tech stack

**Languages:** Python · Julia · Rust · C/C++ · Verilog · MATLAB · TypeScript/React  
**ML / AI:** TensorFlow · PyTorch · scikit-learn · Hugging Face  
**HPC:** MPI · OpenMP · CUDA · Linux · Slurm  
**Simulation:** OpenFOAM · Elmer · Gmsh · FreeCAD · TRNSYS · SolTrace · ANSA · NX CAD · CATIA

---

### 📚 Research

- [Google Scholar](https://scholar.google.com/citations?user=s9fiBJoAAAAJ) · [ORCID](https://orcid.org/0000-0002-6834-5799)
- Recent: *Multiphysics modeling and economic design of a high-temperature PCM thermal energy storage for saturated steam generation*, Applied Thermal Engineering (2025)

---

### 📫 Connect

[LinkedIn](https://www.linkedin.com/in/christophers828269107/) · [Heat Storage Hub](https://heatstoragehub.blogspot.com/) · [AI Through Comics](https://scienceandmathematicmakeeasy.blogspot.com/) · [Google Scholar](https://scholar.google.com/citations?user=s9fiBJoAAAAJ) · 📍 Cáceres, Spain
