<div align="center">

# Where do you draw the line?

**A 3Blue1Brown-style interactive explainer for precision, recall, F1, ROC-AUC, calibration, and the cost of mistakes.**

<p>
  <a href="https://basavaprabhu46.github.io/performance-metrics-in-machine-learning/"><img src="https://img.shields.io/badge/Live_Demo-basavaprabhu46.github.io-6EA8FE?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo"></a>
  <img src="https://img.shields.io/badge/Build-Single_File_(Zero_Dependencies)-4ADE80?style=for-the-badge" alt="Single File">
  <img src="https://img.shields.io/badge/Offline-100%25_Local-C084FC?style=for-the-badge" alt="100% Offline">
  <img src="https://img.shields.io/badge/Story-13_Chapters_·_42_Steps-FBBF24?style=for-the-badge" alt="13 Chapters, 42 Steps">
</p>

<p align="center">
  <a href="#the-story">The Story</a> •
  <a href="#chapter-map">Chapter Map</a> •
  <a href="#interactive-set-pieces">Interactive Set-Pieces</a> •
  <a href="#how-to-run">How to Run</a> •
  <a href="#under-the-hood">Under the Hood</a>
</p>

<br>

<img src="docs/demo.gif" width="100%" alt="Where do you draw the line? - Interactive threshold demonstration" style="border-radius: 8px; box-shadow: 0 20px 40px rgba(0,0,0,0.45);">

<p><em>Act I, Chapter 3 — Dragging the threshold line live across 420 patients. Every dot stays still; every metric, ratio, and formula updates in real time.</em></p>

</div>

---

## Why another metrics explainer?

Most metrics guides hand you formulas:

$$\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN}$$

They rarely answer the questions you actually need:

- **Why does high precision mean a picky model, while high recall means a hungry one?**
- **Why can’t you just average them?** What actually collapses when one score hits zero?
- **Why does a 97%-accurate spam filter do literally nothing?**
- **What is AUC actually the probability of?**
- **Why are calibration and ranking two completely different skills?**
- **And where should you actually draw the line?**

This is **not a metrics dashboard**. It is a **paced, click-through visual lesson** modeled after Grant Sanderson’s (*3Blue1Brown*) core rule:

> **Show the visual first. Let the student play with it. Give it an honest name. Show the formula last.**

Every number on screen is computed live from two fixed synthetic datasets — nothing is canned or faked.

---

## The Story

The entire lesson follows two contrasting classification worlds:

| Dataset | Total Samples | Positives | The Stakes | The Danger |
| :--- | :---: | :---: | :--- | :--- |
| **Cancer Screening** | 420 patients | 160 sick | Caught early = life saved | **False Negative** (sending a sick patient home) |
| **Email Spam** | 1,000 emails | 30 spam | Clean inbox | **False Positive** (dropping a job offer into the void) |

Moving the threshold has opposite real-world consequences in each world. In Chapter 12, we flip between the two and watch the exact same model demand two radically different decision thresholds.

---

## Chapter Map

13 chapters across 5 acts, spanning 42 discrete interactive steps:

| Act | # | Chapter | Key Intuition | Visual / Interaction |
| :--- | :---: | :--- | :--- | :--- |
| **Act I: The Basics** | **1** | **The Line** | A model outputs a suspicion score, not an answer. *You* pick the cutoff. | Interactive scatter plot of 420 patients; drag the threshold. |
| | **2** | **Four Outcomes** | Every classification metric is just a ratio of four cells: $TP, FN, FP, TN$. | Interactive confusion matrix with dot highlight overlays. |
| | **3** | **Precision** | *Trust in the alarm.* When it rings, how often is it real? | Focus on the flagged crowd; precision formula emerges live. |
| | **4** | **Recall** | *Hunger for truth.* Of all the sick people out there, how many did you find? | Focus on the sick crowd; recall formula emerges live. |
| **Act II: The Balance** | **5** | **The Tradeoff** | Pushing one up pulls the other down. The PR curve is every line you could have drawn. | Live PR curve trace; presets for Max F1, Recall $\ge$ 0.85, Precision $\ge$ 0.70. |
| | **6** | **F1 Score** | Arithmetic mean is a liar ($0.9$ and $0.0$ average to $0.45$). F1 is the harmonic mean — it collapses if either fails. | Interactive 2D harmonic collapse visualizer with draggable $P$ and $R$. |
| | **7** | **$F_\beta$** | When missing cancer is 10× worse than a false alarm, balance is wrong. $\beta$ tilts the scale. | Continuous $\beta$ slider ($F_2$, $F_{0.5}$) with live contour shifts. |
| **Act III: Ranking & Honesty** | **8** | **Accuracy's Lie** | When spam is 3% of your inbox, a model that marks *everything* as safe is 97% accurate — and completely useless. | The 1,000-email dataset; accuracy stays at $97.0\%$ while recall drops to $0.0\%$. |
| | **9** | **ROC & AUC** | ROC traces true alarms against false alarms. AUC is simply: *the chance a random positive outscores a random negative*. | Animated Monte Carlo pair test sampling live patients. |
| | **10** | **Calibration** | A model can rank perfectly while lying about probabilities. $0.90$ should mean 9-in-10 are sick. | Calibration curve (ECE) with instant toggle between overconfident and calibrated. |
| **Act IV: Many Classes** | **11** | **Many Classes** | Multi-class averaging: Macro treats every disease equally; Micro treats every patient equally; Weighted balances by support. | 3-class scorecard (Benign, Suspicious, Malignant) with draggable support distributions. |
| **Act V: Decisions** | **12** | **Cost of Mistakes** | Stop picking thresholds by F1. Put a dollar/life cost on $FN$ vs $FP$, then minimize expected cost. | Dynamic cost curve with real-time argmin tracking; one-click flip between Screening and Spam. |
| | **13** | **Check Yourself** | 3 conceptual checkpoints with immediate feedback, detailed scoring, and a full recap. | In-app interactive quiz with instant rationale and review. |

---

## Interactive Set-Pieces

<table width="100%">
<tr>
  <td width="50%" align="center">
    <img src="docs/screenshots/pr-curve.png" alt="Precision-Recall Curve">
    <br><b>Act II: The Precision–Recall Curve</b>
    <p>Trace the trade-off line by line. Select presets (Max F1, High Recall, High Precision) and watch the scatter plot reclassify instantly.</p>
  </td>
  <td width="50%" align="center">
    <img src="docs/screenshots/f1-collapse.png" alt="F1 Harmonic Collapse">
    <br><b>Act II: Why Harmonic Mean?</b>
    <p>Drag $P$ and $R$ apart. Watch the arithmetic mean stay deceptively high while the harmonic mean collapses toward the broken score.</p>
  </td>
</tr>
<tr>
  <td width="50%" align="center">
    <img src="docs/screenshots/roc.png" alt="ROC and AUC">
    <br><b>Act III: AUC as a Ranking Test</b>
    <p>Watch an animated random positive and negative sample drawn repeatedly: AUC is just how often the sick patient scores higher.</p>
  </td>
  <td width="50%" align="center">
    <img src="docs/screenshots/calibration.png" alt="Calibration and Reliability">
    <br><b>Act III: Calibration vs Ranking</b>
    <p>Flip between overconfident and calibrated states. The ROC curve doesn't flinch, but the Expected Calibration Error (ECE) tells all.</p>
  </td>
</tr>
<tr>
  <td width="50%" align="center">
    <img src="docs/screenshots/multiclass.png" alt="Multiclass Averaging">
    <br><b>Act IV: Macro vs Micro vs Weighted</b>
    <p>Drag the prevalence of rare vs common classes. See how switching from Macro to Micro flips the headline metric on the exact same predictions.</p>
  </td>
  <td width="50%" align="center">
    <img src="docs/screenshots/cost.png" alt="Cost of Mistakes">
    <br><b>Act V: Cost Curves & The Optimal Cutoff</b>
    <p>Set a cost for false negatives and false positives. Find the minimum-cost threshold for medical screening vs spam filtering.</p>
  </td>
</tr>
</table>

---

## Navigation & Shortcuts

- **Advance / Step back:** Click **Next** / **Back**, or press `→` / `←` / `Space`.
- **Chapter ticks:** Click any tick in the top progress rail to jump directly to that chapter.
- **Deep links:** Share or bookmark exact steps with hash links (e.g., `#5.2`, `#9.2`, `#12.2`).
- **Responsive:** Fluid wide desktop stage (SVG visual + 372px telemetry rail); gracefully stacks on tablets and mobile screens.
- **Accessibility:** Honors `prefers-reduced-motion` for all transitions and camera zooms; clean `:focus-visible` styling for keyboard navigation.

---

## How to Run

### Option 1: Live in your browser
Open the GitHub Pages deployment:  
👉 **[https://basavaprabhu46.github.io/performance-metrics-in-machine-learning/](https://basavaprabhu46.github.io/performance-metrics-in-machine-learning/)**

### Option 2: Run locally (Zero install)
Just clone and double-click `index.html`:

```sh
git clone https://github.com/Basavaprabhu46/performance-metrics-in-machine-learning.git
cd performance-metrics-in-machine-learning
open index.html
```

Or serve it with any local server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## Under the Hood

- **Single file:** Exactly one self-contained `index.html` file (~103 KB).
- **Zero dependencies:** No external JS libraries, no CDNs, no CSS frameworks, no analytics, no fonts to fetch. Works completely offline on a plane.
- **System typography:** Premium serif formulas rendered in native system type (`Iowan Old Style`, `Palatino`, `Georgia`) with `SF Mono` / `Menlo` for live telemetry.
- **Real math engine:** Deterministic Mulberry32 PRNG generates stable, believable patient distributions and scores on every reload.
- **SVG rendering:** Vector-sharp graphics on 4K/Retina displays with GPU-accelerated CSS transforms.

---

## Project Structure

```
performance-metrics-in-machine-learning/
├── index.html              # The entire application (self-contained)
├── README.md               # Documentation and visual guide
├── .gitignore              # Ignores local OS files and temp captures
├── docs/
│   ├── demo.gif            # 42-frame animated walkthrough
│   └── screenshots/        # High-res retina renders of key chapters
│       ├── threshold.png
│       ├── pr-curve.png
│       ├── f1-collapse.png
│       ├── roc.png
│       ├── calibration.png
│       ├── multiclass.png
│       └── cost.png
└── reference/
    ├── concept.html        # Original visual architecture & design tokens
    └── concept-hero.png    # Approved prototype reference
```

---

## Inspirations & Further Reading

- [Grant Sanderson (3Blue1Brown)](https://www.3blue1brown.com/) for pioneering visual, intuition-first mathematical pedagogy.
- [Fawcett (2006) — *An introduction to ROC analysis*](https://www.sciencedirect.com/science/article/pii/S016786550500303X) for the formal connection between ROC, AUC, and Wilcoxon–Mann–Whitney ranking.
- [Niculescu-Mizil & Caruana (2005) — *Predicting Good Probabilities With Supervised Learning*](https://www.cs.cornell.edu/~caruana/ctp/ct.papers/caruana.icml05.pdf) for calibration curves and reliability diagrams.

---

<div align="center">

Built by **[Basava Prabhu](https://github.com/Basavaprabhu46)**

*If this helped clarify where to draw the line for your models, consider leaving a ⭐ on GitHub!*

</div>
