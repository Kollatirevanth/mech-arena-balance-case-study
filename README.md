# mech-arena-balance-case-study
About the issuse of the debuffing the old mechs 
# *Mech Arena*: New Releases vs. Legacy Nerfs — A Data Analyst Case Study

**Author:** Revanth Siva Sai Kollati  
**Role:** Data Analyst & Player Experience Researcher (Independent Project)  
**Tools:** Python (`pandas`, `numpy`, `scipy`, `matplotlib`), Statistical Testing, Sentiment Analysis  
**Data Sources:** Official Plarium Rebalance Patch Notes (Wave 4 — Mar 2026 & Wave 7 — Dec 2026), Plarium Forums, and Reddit (`r/mecharena`)

---

## 1. Executive Summary
Building a competitive hangar in *Mech Arena* takes months of grinding A-Coins or spending real money on upgrades, pilots, and implants. Across 2026, Plarium rolled out frequent seasonal releases alongside multi-wave balance patches. While buffs revived underused mechs, repeated nerfs to established staples created **"investment whiplash"** for players.

This case study analyzes exact stat deltas across **Rebalance Waves 4 and 7**, tests three data-driven hypotheses, and proposes practical, retention-focused recommendations from both a **gamer’s and data analyst’s perspective**.

---

## 2. The Gamer’s Problem
From a player’s seat, balance patches directly change the value of the time and resources sitting in your hangar:
* **Legacy Nerfs:** Heavily upgraded staples like *Eclipse* received repeated nerfs, leaving players feeling punished for maxing out meta picks.
* **Buff-to-Nerf Whiplash:** *Outlaw* was buffed in Wave 4 (`+20%` speed and through-wall targeting), then hit with a `-40%` ability-range cut in Wave 7 (`100m → 60m`).
* **Trust Risk:** Community discussions frequently question investing in current meta gear if dominant picks can be scaled back without compensation.

**Core Analytical Question:** *How do 2026 rebalance waves shift effective power between buffed/newer options and legacy hangar staples, and what does that mean for player trust?*

---

## 3. Data & Patch Breakdown (Waves 4 & 7)

| Mech | Patch Wave | Action | Stat Delta (Before → After) | Player / Meta Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Eclipse** | Wave 4 (Mar 2026) | **Nerf** | Phase Cloak: `10s → 8s` (`-20%`)<br>Cooldown: `9s → 10s` (`+11%`) | Reduced stealth uptime on a core close-range staple. |
| **Salvor** | Wave 4 (Mar 2026) | **Buff** | HP: `+40%`<br>Self-Heal: `+49%` | Strong survivability boost for support builds. |
| **Outlaw** | Wave 4 (Mar 2026) | **Buff** | Mech Speed: `+20%`<br>Through-wall targeting | Pushed Outlaw into dominant meta status. |
| **Outlaw** | Wave 7 (Dec 2026) | **Nerf** | Ability Range: `100m → 60m` (`-40%`) | Classic whiplash—forced close-range play without extra HP. |
| **Onyx** | Wave 7 (Dec 2026) | **Buff** | Ability Damage: `+29%`, adds `2s EMP`, bonus dmg vs. low HP | Revived a lagging legendary mech. |
| **Scorpius** | Wave 7 (Dec 2026) | **Buff** | Charges: `1 → 2`, Range: `75m → 90m` (`+20%`), Damage `x5`, Shield Dmg `x4` | Made an underpicked attacker viable again. |

---

## 4. Testable Hypotheses

| # | Hypothesis | Null ($H_0$) vs. Alternative ($H_1$) | Statistical Test |
| :--- | :--- | :--- | :--- |
| **H1** | **Buff vs. Nerf Magnitude** | **$H_0$:** Mean absolute % stat change is equal between buffs and nerfs.<br>**$H_1$:** Buffs to underused mechs have a larger % swing than nerfs. | Mann-Whitney U Test |
| **H2** | **Buff-to-Nerf Whiplash** | **$H_0$:** Prior buff status is independent of later nerf probability.<br>**$H_1$:** Previously buffed mechs are more likely to be nerfed later. | Fisher’s Exact Test |
| **H3** | **Community Sentiment** | **$H_0$:** Negative sentiment share is equal across buff-heavy and nerf-heavy waves.<br>**$H_1$:** Negative sentiment is higher when high-investment meta mechs are nerfed. | Two-Proportion *z*-Test |

*(Note: H2 contingency counts and H3 sentiment counts in `mech_arena_case_study.py` use sample placeholder values that can be updated with your own collected CSV data.)*

---

## 5. Key Visualizations

### Wave 4 & Wave 7 Stat Shifts
![Mech Arena Stat Shifts](mech_arena_stat_shifts.png)

### Outlaw Buff-to-Nerf Whiplash
![Outlaw Ability Range Timeline](outlaw_whiplash_chart.png)

### Community Sentiment Comparison (Sample)
![Community Sentiment Chart](community_sentiment.png)

---

## 6. Key Insights
1. **Stat Whiplash Erodes Trust:** *Outlaw* jumping from a Wave 4 mobility/targeting buff to a `-40%` range cut in Wave 7 illustrates why players hesitate to invest A-Coins or money into top picks.
2. **Buffs Revive Metas Without Punishing Veterans:** Wave 7 upgrades to *Onyx* and *Scorpius* (and Wave 4’s *Salvor* buff) add variety while respecting existing hangars.
3. **Lack of Compensation Drives Backlash:** Players consistently ask for implant/pilot resets whenever heavily invested mechs are nerfed.

---

## 7. Recommendations
1. **Free Reset Windows:** Whenever a mech loses more than `15%` of a core ability stat, offer a 7-day free implant/pilot reset.
2. **Counter-First Balancing:** Prioritize buffing underpicked legacy mechs before nerfing popular hangar staples.
3. **Transparent Balance Cadence:** Publish seasonal patch windows in advance so F2P and spending players can plan upgrades safely.

---

## 8. How to Run Locally

```bash
# Clone the repository
git clone [https://github.com/Kollatirevanth/mech-arena-balance-case-study.git](https://github.com/Kollatirevanth/mech-arena-balance-case-study.git)
cd mech-arena-balance-case-study

# Install dependencies
pip install pandas numpy scipy matplotlib

# Run the analysis and generate charts
python mech_arena_case_study.py
