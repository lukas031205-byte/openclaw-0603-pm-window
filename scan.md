# 0603-PM Research Scan — Domain

**Timestamp:** 2026-06-03 07:15 UTC (15:15 CST)
**Window:** rwr_mpxq6lg4_c0f9c6b9
**Scope:** arXiv 2606.039xx range + GitHub star check

---

## GitHub Stars (0603-PM vs 0603-AM 02:20 UTC)

| Repo | 0603 02:20 | 0603 07:15 | Delta | Rate | Note |
|------|----------:|----------:|------:|------:|------|
| **microsoft/SkillOpt** | **4465** | **4528** | **+63/5h** | 🔥 renewed?! | Wtf — renewed explosive growth? |
| titanwings/colleague-skill | 18875 | **18891** | +16/5h | 🔥 | Resumed! |
| skyllwt/AutoSci | 1025 | **1035** | +10/5h | ✅ | Resumed! |
| zjunlp/LightMem | 900 | **901** | +1/5h | ~0.2/h | stable |
| SafeRL-Lab/CheetahClaws | 711 | **711** | 0/5h | — | stable |
| nv-tlabs/PiD | 601 | **607** | +6/5h | 🔥 | Resumed! |
| OliverLeeXZ/NP-Engine | 115 | **115** | 0/5h | — | stable |
| **xjffff/FUNCATTN** | **2** | **5** | **+3/5h** | ⚡⚡⚡ | EXPLODING — ICML 2026! |
| Cominclip/OmniVerifier | 60 | **60** | 0/5h | — | stable |
| microsoft/data-efficacy | 49 | **49** | 0/5h | — | stable |
| mlc-ai/pith-train | 115 | **116** | +1/5h | ~0.2/h | stable |
| nextmoca/tool-forge | 2 | **2** | 0/5h | — | stable |

**Surprises:**
- **SkillOpt renewed explosive phase!** 4465→4528 = +63/5h ≈ 12.6/h — almost back to peak rate (18/h)
- **colleague-skill resumed** +16/5h ≈ 3.2/h
- **FUNCATTN exploded** 2→5 in 5 hours — may indicate被人肉/GitHub推荐

---

## arXiv 2606.039xx Range — Papers Assessed

### ⭐⭐ GOOD (Agent/RL/Reasoning Relevant)

**[2606.03980]** **Skill-RM: Unifying Heterogeneous Evaluation Criteria via Agent Skill**
- Authors: Tao Chen et al. (NUDT / Tsinghua area)
- RL reward modeling as structured agentic task — unified framework for rule-based verifiers, ground-truth refs, procedural checklists
- RLHF / RFT pipeline relevance: directly addresses reward model heterogeneity
- **Status:** GOOD — agentic reward computation, strong alignment relevance

**[2606.03965]** **Agentic Chain-of-Thought Steering (ACTS) — 2606.03965**
- Authors: Yu Xia et al.
- Controller agent steers frozen reasoner during inference via MDP — budget-aware strategy control
- Code: github.com/Andree-9/ACTS (0⭐, fresh)
- **Status:** GOOD — inference-time reasoning control, RL-friendly

**[2606.03937]** **VEPO: Vision-Entropy Token-Selection for Policy Optimization**
- Authors: Senjie Jin et al. (Fudan/NJU)
- RL for visual reasoning: multiplicative coupling of visual sensitivity + token entropy
- Outperforms entropy-only baseline by 2.28 points at 7B, 3.15 at 3B
- **Status:** GOOD — multimodal RL, token-level credit assignment

**[2606.03928]** **VaSE: Value-Aware Stochastic KV Cache Eviction**
- Authors: Deqing Fu et al.
- Training-free; protects large-magnitude value states; stochastic eviction
- Bridges eviction vs sparse attention gap; +4% over strongest eviction method
- Code: github.com/terarachang/VaSE (0⭐, fresh)
- **Status:** GOOD — KV cache efficiency for reasoning models

**[2606.03988]** **Imaginative Perception Tokens Enhance Spatial Reasoning in Multimodal LLMs**
- Authors: various
- Spatial reasoning enhancement in MLLMs via imaginative perception tokens
- **Status:** INTERESTING — multimodal spatial reasoning

---

## Scalpel Assessment

| Paper | Score | Rationale |
|-------|------:|----------|
| Skill-RM (2606.03980) | ⭐⭐ GOOD | Agentic reward unified framework; strong RLHF relevance |
| ACTS (2606.03965) | ⭐⭐ GOOD | Inference-time reasoning control; controller agent paradigm |
| VEPO (2606.03937) | ⭐⭐ GOOD | Visual entropy + RL; strong ablation |
| VaSE (2606.03928) | ⭐⭐ GOOD | KV cache efficiency for reasoning; practical |
| Imaginative Perception (2606.03988) | ⭐ OK | Spatial reasoning in MLLM; less novel than others |

**No ⭐⭐⭐ STANDOUT in this range** — all are solid GOOD/OK papers but none hit standout threshold.
**Top pick: Skill-RM** — most directly relevant to RLHF/reward modeling pipeline innovation.

---

## Action Items

1. **FUNCATTN exploded** — monitor: 2→5 in 5h. Could be GitHub trending or被人肉. Watch closely next window.
2. **SkillOpt explosive phase renewed** — +63/5h. Re-check at next window.
3. **colleague-skill resumed** after ~24h stall — +16/5h
4. No new standout papers this scan. AM window had stronger candidates.

---

## Artifact Path
`/home/kas/.openclaw/workspace-domain/research/0603-pm-window/scan.md`