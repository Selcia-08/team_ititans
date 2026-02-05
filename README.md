# 🌌 EthoSync: The Ethics-First Logistics OS

[![Project Status: Active](https://img.shields.io/badge/Project%20Status-Active-brightgreen.svg?style=for-the-badge)](https://github.com/Selcia-08/team_ititans)
[![Built with Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![AI Powered](https://img.shields.io/badge/AI-Transformers.js-blueviolet?style=for-the-badge)](https://huggingface.co/docs/transformers.js)
[![Engine: ETHOS-Logic](https://img.shields.io/badge/Engine-ETHOS--Logic-orange?style=for-the-badge)](#the-eips-formula)

**EthoSync** is a revolutionary last-mile delivery optimization platform that prioritizes **human impact** and **ethical urgency** over pure operational efficiency. Designed for the 2026 Codeathon, it aligns logistics with human values using cutting-edge NLP and Reinforcement Learning.

---

## 🚀 The Vision: Orchestro-Aligned Logistics
In a world where algorithms usually chase the "lowest cost," EthoSync chases the "highest value." We've redesigned the delivery pipeline to ensure that **life-saving medicine** and **critical legal documents** are never stuck behind a routine consumer parcel.

### 🧠 The ETHOS-Logic Fusion
Our system doesn't rely on simple checkboxes. It uses a **Local BERT Model** (`bert-base-uncased`) to understand the semantic intent of every package. It infers the moral risk of delay and the social benefit of speed.

---

## 🛠️ Technical Architecture

### 1. Semantic Inference (The "Brain")
- **Mechanism**: Zero-Shot Semantic Similarity via Transformers.js.
- **Privacy**: 100% Local Browser Inference. No data leaves the device.
- **Scoring**: Calculates the **EIPS (Ethical Importance & Priority Score)**.

### 2. Multi-Objective Routing (The "Engine")
We utilize a **Reinforcement Learning (RL) Greedy Policy** with a custom Reward Function:
$$Reward = \frac{k_{efficiency}}{distance} + k_{ethics} \times \left( \frac{EIPS}{100} \right)$$
- **Along-the-Way Trade-off**: Intelligently delivers low-priority items if they reside on the optimal spatial path to a high-priority destination, preventing unnecessary backtracking.
- **Enlarged Localities**: Groups items within a **15km city radius** into single-truck assignments to maximize neighborhood density.

### 3. Real-Time Visualization
- **Google Maps Integration**: Leverages the **Directions API** for precise road-map paths.
- **Dynamic GPS Hub**: Automatically detects the user's device location to set the starting distribution hub.

---

## 📦 System Features

### 🏢 Shipper Audit
- **Automatic NLP Classification**: Identifies if a package belongs to *Life-Critical*, *Health & Safety*, or *Essential Livelihood* domains.
- **XAI (Explainable AI)**: Provides a human-readable justification for the assigned ethical score.

### 📊 Carrier Insights
- **Ethical vs. Traditional Comparison**: A toggle that shows the massive impact of ethical sorting vs. standard FIFO (First-In-First-Out).
- **Handling Recommendations**: AI-driven tips for carriers on how to manage critical payloads.

### 🛣️ Last-Mile Control
- **Interactive Routing Map**: Color-coded road paths with waypoint sequencing.
- **Efficiency Dashboard**: 
  - ✅ **Trips Reduced**
  - ✅ **Distance Saved**
  - ✅ **Critical Deliveries Accelerated**

---

## 💻 Tech Stack
- **Framework**: `Next.js 14` (App Router)
- **Styling**: `Vanilla CSS` with high-end **Glassmorphism** aesthetics.
- **Visuals**: `Framer Motion` (Animations), `Lucide React` (Iconography).
- **Logistics**: `Google Maps JavaScript API`, `Google Directions Service`.
- **AI Engine**: `Transformers.js` / `ONNX Runtime`.

---

## 🏗️ Installation & Setup

1. **Clone the Repo**:
   ```bash
   git clone https://github.com/Selcia-08/team_ititans.git
   cd team_ititans
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Configure API Keys**:
   Create a `.env.local` file and add your Google Maps API key:
   ```env
   NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_key_here
   ```

4. **Launch Application**:
   ```bash
   npm run dev
   ```

---

## 🏆 Team ititans
- **Raghav Somasundaram** (Project Lead & Core Architect)
- **Engineered with Orchestro-Aligned Intelligence**

---
*EthoSync: Because some deliveries shouldn't have to wait.*
# team_ititans
