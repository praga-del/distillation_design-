# ⚗️ DistillAI — Distillation Column Design Assistant

> An AI-powered McCabe-Thiele distillation design tool for binary systems. Built as a 3rd-year Chemical Engineering project.

![DistillAI Preview](https://img.shields.io/badge/Status-Live-teal?style=flat-square) ![License](https://img.shields.io/badge/License-MIT-amber?style=flat-square) ![No Backend](https://img.shields.io/badge/Backend-None-blue?style=flat-square) ![Pure HTML](https://img.shields.io/badge/Stack-HTML%20%2B%20JS-green?style=flat-square)

---

## 🔬 What It Does

DistillAI replaces HYSYS/Aspen for **simple binary distillation design**. You input your system, and it instantly outputs:

| Output | Method |
|--------|--------|
| Minimum reflux ratio R_min | Underwood pinch approximation |
| Operating reflux ratio R | User-set multiplier × R_min |
| Number of theoretical trays | McCabe-Thiele stepping algorithm |
| Optimal feed tray location | Automatic switching logic |
| Column diameter | Vapour flow + velocity correlation |
| AI design recommendation | Rule-based engineering advisory |

**Included Presets:**
- Benzene – Toluene (1 atm)
- Ethanol – Water (1 atm)
- Methanol – Water (1 atm)
- Custom VLE (enter your own data points)

---

## 🚀 Deploy to GitHub Pages (3 steps)

### Step 1 — Create the repo
```bash
# On your local machine:
git init distillai
cd distillai
# Copy index.html into this folder
git add index.html
git commit -m "Initial commit: DistillAI distillation assistant"
```

### Step 2 — Push to GitHub
```bash
# Create a new repo on github.com (name it: distillai)
git remote add origin https://github.com/YOUR_USERNAME/distillai.git
git branch -M main
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Source: `Deploy from a branch`
3. Branch: `main` / `/ (root)`
4. Click **Save**
5. Your site will be live at: `https://YOUR_USERNAME.github.io/distillai`

> ⏱️ Takes ~1–2 minutes to go live after enabling.

---

## 📐 Engineering Background

### McCabe-Thiele Method
The McCabe-Thiele graphical method is the standard approach for designing binary distillation columns assuming:
- **Constant Molar Overflow (CMO)** — equimolar overflow in each section
- **Ideal tray efficiency** (Murphree = 1.0 for theoretical trays)
- **Total condenser**, partial reboiler

### Key Equations

**Rectifying operating line:**
```
y = R/(R+1) · x + xD/(R+1)
```

**Feed (q-line):**
```
y = q/(q-1) · x − xF/(q-1)
```

**Stripping operating line:**
Passes through (xB, xB) and the intersection of rectifying line + q-line.

**Minimum reflux (Underwood):**
```
Rmin = (xD − y_pinch) / (y_pinch − x_pinch)
```

**Column diameter:**
```
D = √(4 · V_vol / (π · U_vapour))
```

---

## 🛠 Tech Stack

| Component | Technology |
|-----------|-----------|
| UI + Logic | Vanilla HTML + CSS + JavaScript |
| Charts | Chart.js 4.4 |
| Fonts | Google Fonts (Syne, DM Mono, Lora) |
| Hosting | GitHub Pages |
| Backend | **None** — fully client-side |

---

## 📂 File Structure

```
distillai/
└── index.html       ← Everything in one file, zero dependencies to install
```

---

## ⚠️ Limitations & Assumptions

- Binary systems only (two-component)
- Constant molar overflow (CMO) assumed
- Theoretical trays (Murphree efficiency = 1.0)
- Apply tray efficiency correction (~0.6–0.8) for real columns
- Column diameter uses simplified ideal vapour density

---

## 📖 Curriculum Reference

This project maps to:
- **Mass Transfer & Separations** — binary VLE, distillation theory
- **ChE Design** — column sizing, operating conditions
- **Process Simulation** — McCabe-Thiele, Underwood equation

---

## 👨‍🔬 Author

Built by a 3rd-year Chemical Engineering student as a demonstration of **AI-assisted process design** tooling.

---

*For educational purposes. Always verify designs with rigorous simulation software (Aspen Plus, HYSYS) for industrial application.*
