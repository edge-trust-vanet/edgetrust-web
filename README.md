# EdgeTrust-VANET Web Platform

**Interactive Research Portal, Microscopic Mobility Simulation, Four-Tier Architecture Visualizer, and Research Showcase**

[![React](https://img.shields.io/badge/React-18-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0%2B-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0%2B-purple.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4%2B-38B2AC.svg)](https://tailwindcss.com/)
[![Firebase Hosting](https://img.shields.io/badge/Hosting-Firebase-orange.svg)](https://firebase.google.com/)
[![Submodule](https://img.shields.io/badge/Git%20Submodule-edgetrust--core-blue.svg)](https://github.com/edge-trust-vanet/edgetrust-core)
[![License](https://img.shields.io/badge/License-Academic%20Research-lightgrey.svg)]()

---

## Welcome to EdgeTrust-VANET Web

`edgetrust-web` is the public-facing interactive research portal, visualization dashboard, and documentation hub for the **EdgeTrust-VANET** project.

While our C++ discrete-event simulation engine runs in [edgetrust-core](https://github.com/edge-trust-vanet/edgetrust-core) and our model training pipelines run in [edgetrust-ml](https://github.com/edge-trust-vanet/edgetrust-ml), this web application brings everything together visually. It gives researchers, evaluators, and automotive engineers an intuitive, hands-on way to explore how decentralized trust management and edge machine learning protect connected autonomous vehicles in real time.

---

## What Makes This Platform Unique

Rather than presenting dry tables and static PDF figures, `edgetrust-web` makes vehicular cybersecurity tangible and interactive:

1. **60 FPS Microscopic Mobility Simulator (`VanetCanvas.tsx`)**  
   A custom HTML5 Canvas engine modeling multi-lane vehicular corridors. Watch vehicles exchange 10 Hz Dedicated Short-Range Communications (DSRC / IEEE 802.11p) Basic Safety Messages (BSMs), see RSU sensing zones, and watch compromised vehicles change from green (trusted) to amber (suspicious) to red (quarantined) as trust degrades.

2. **Four-Tier Architecture Explorer**  
   An interactive walkthrough explaining each layer of defense:
   - **Tier 1 (OBU Kinematic Firewall):** How lightweight dead-reckoning checks on the car drop 34.2% of spoofed messages before multi-hop transmission.
   - **Tier 2 (Edge RSU Engine):** Real-time 14-feature extraction and sub-microsecond C++ machine learning inference.
   - **Tier 3 (Regional Fog Ledger):** Multi-RSU consensus, vehicle handover tracking, and discrepancy resolution ($|\Delta| > 0.20$).
   - **Tier 4 (Central SDN Controller):** Dynamic Dijkstra routing that automatically detours critical safety packets around severed or compromised backhaul links.

3. **17-Model Benchmark Suite & Live Explorer**  
   Filter, compare, and analyze 17 machine learning algorithms evaluated across 3,539 unseen test vehicles. View latency-vs-accuracy Pareto trade-offs, model sizes, and confusion matrices.

4. **16-Attack Misbehavior Taxonomy**  
   Detailed, interactive breakdowns of vehicular attack models (constant/random position spoofing, sudden stop illusions, Sybil congestion storms, message replays, and blackhole drops) aligned with VeReMi, VeReMi-NextGen, and V-RADD benchmarks.

5. **285-Paper Literature Survey Explorer (`Survey.tsx`)**  
   A searchable, structured catalog and critical synthesis of 285 peer-reviewed publications covering cryptographic PKI standards, trust management evolution, and vehicular edge computing.

6. **Engineering Devlog & Timeline (`Blog.tsx`)**  
   A chronological record documenting our engineering journey from initial mathematical formulation to SUMO/Veins co-simulation and SDN fault-tolerance validation.

---

## System Architecture

```
edgetrust-web/src/
├── components/
│   ├── Nav.tsx               # Minimalist persistent navigation bar with route synchronization
│   └── VanetCanvas.tsx       # Microscopic mobility simulation engine (HTML5 Canvas 60 FPS)
├── pages/
│   ├── Landing.tsx           # Primary research portal, architecture explorer, benchmark suites
│   ├── Survey.tsx            # Systematic literature survey reader (285 analyzed publications)
│   ├── Blog.tsx              # Engineering devlog index with tag-based filtering
│   └── BlogPost.tsx          # Technical devlog article reader with code syntax rendering
└── data/                     # Structured JSON research benchmarks, metrics, and literature survey
```

---

## Tech Stack

- **Frontend Framework:** React 18 (Functional components with TypeScript)
- **Build Tool:** Vite 5 (instant Hot Module Replacement)
- **Styling:** Tailwind CSS with responsive dark-mode styling
- **Icons:** Lucide React
- **Routing:** React Router DOM v6
- **Graphics Engine:** Native HTML5 Canvas 2D Context with `requestAnimationFrame` synchronization
- **Hosting:** Firebase Hosting with global CDN edge delivery

---

## Getting Started Locally

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) (version 18.0 or higher) and `npm` installed:

```bash
node -v
npm -v
```

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/edge-trust-vanet/edgetrust-web.git
   cd edgetrust-web
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

4. **Production Build & Preview:**
   ```bash
   npm run build
   npm run preview
   ```

5. **Deploy to Firebase Hosting:**
   ```bash
   firebase deploy --only hosting
   ```

---

## Project Ecosystem

This repository is one of three interconnected components of the **EdgeTrust-VANET** framework:

- **[edgetrust-core](https://github.com/edge-trust-vanet/edgetrust-core)**: The main C++ simulation and edge intelligence engine built on OMNeT++, SUMO, and Veins. Contains full Highway and Erlangen City deployments. Includes `edgetrust-web` as a git submodule.
- **[edgetrust-ml](https://github.com/edge-trust-vanet/edgetrust-ml)**: Machine learning pipelines, 14-feature leakage-free data extraction, 17-model benchmark suite, and embedded C++ predictor exporter.
- **[edgetrust-web](https://github.com/edge-trust-vanet/edgetrust-web)**: This repository — the visual demonstration portal, architecture explorer, and research dissemination hub.

---

## Research Team and Institutional Affiliation

Developed by **Team 43** under the guidance of **Dr. Neethu M R** at **Amrita Vishwa Vidyapeetham, Amrita School of Computing, Coimbatore, India**:

- **Dr. Neethu M R** - *Project Supervisor & Assistant Professor, Department of Computer Science and Engineering* (`mr_neethu@cb.amrita.edu`)
- **Madisetty Mounik Sai** - *Undergraduate Researcher* (`cb.sc.u4cse23561@cb.students.amrita.edu`)
- **Edavalapati Aashiq** - *Undergraduate Researcher* (`cb.sc.u4cse23560@cb.students.amrita.edu`)
- **Chitturi Vivek Vardhan** - *Undergraduate Researcher* (`cb.sc.u4cse23360@cb.students.amrita.edu`)
- **Nishanth K** - *Undergraduate Researcher* (`cb.sc.u4cse23523@cb.students.amrita.edu`)
- **Juturu Naga Abhinava Sai** - *Undergraduate Researcher* (`cb.sc.u4cse23563@cb.students.amrita.edu`)

---

## Academic Citation

```bibtex
@inproceedings{edgetrust_vanet_2026,
  author    = {Neethu, M. R. and Mounik Sai, M. and Aashiq, E. and Vivek Vardhan, C. and Nishanth, K. and Abhinav, J.},
  title     = {EdgeTrust-VANET: A Decentralized Four-Tier Hierarchical Trust Management and Kinematic Filtering Framework for Vehicular Ad-Hoc Networks},
  booktitle = {Proceedings of the IEEE International Conference on Communications (ICC) / VTC},
  year      = {2026},
  pages     = {1--8},
  address   = {Coimbatore, India}
}
```
