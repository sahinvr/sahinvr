# Hi, I'm Veysel Rojhat Şahin

Software engineer building reliable local-first AI tools, audio runtimes, and physics-informed Python applications.

## Featured Projects

### [StrataScan (`sahinvr/stratascan`)](https://github.com/sahinvr/stratascan) · [v0.3.5 Release →](https://github.com/sahinvr/stratascan/releases/tag/v0.3.5)
Physics-informed near-surface seismic first-break picking (P & SH), 1D/2D refraction inversion, harmonic Vs30, and deterministic TBDY 2018 geotechnical reporting — **Python · FastAPI · LightGBM · Streamlit · Docker**

Key highlights:
- Engineered a **dual-phase hybrid picking pipeline** combining quiet-weighted 50/60 Hz Butler–Russell notch filtering, causal STA/LTA & Maeda AIC, dedicated **P & SH 35-feature AIC-free LightGBM** models (native `.txt`, zero pickle), and velocity-cone/PAVA monotonicity filtering — validated zero-shot across 4 independent real-field MIT datasets (20 shots, 453 human GT traces; `2.81–3.04 ms` MAE).
- Built **1D 1–3 layer refraction & 2D dipping-layer Hagedoorn Plus-Minus** inversion (`SurveyLine` reciprocal QC, SH `+/-` polarity stacking) with strict `P` vs. `SH` geophysical integrity, harmonic `Vs30`, and a **100% deterministic TBDY 2018 Table 16.1** engine (`Vs30`, `(N60)30`, `(cu)30`, `ZF`/`ZE`) paired with `.stratascan.json` SHA-256 audit trails and bilingual PDF reports.
- Shipped a **decoupled FastAPI v1 + bilingual (EN/TR) 5-tab Streamlit workstation** with click-to-inspect Human-in-the-Loop (HIL) overrides, 4-panel XAI diagnostics, `.sgt`/SeisImager/Geopsy ecosystem bridges, multi-target Docker, and GitHub Actions CI (`164/164` tests, `mypy --strict`, `ruff` clean).

### [Elmali (`Ronican/elmali`)](https://github.com/Ronican/elmali) · [My commits on `main` →](https://github.com/Ronican/elmali/commits/main?author=sahinvr)
Local AI Strudel live-coding music studio — **TypeScript · React · Fastify · SQLite/FTS5 · WebAudio/Strudel**

Key contributions:
- Built isolated local CLI music engines (**Antigravity / `agy`** and **Claude Code / `claude`**) with strict tool denial, allowlisted environments, prompt-cache separation, and token-efficiency optimizations.
- Expanded the sandboxed WebAudio/Strudel runtime: worklet-free `superdough` synths & effects, native 5-voice stereo `supersaw`, local CC0 percussion pack, opt-in 4-bar live crossfade editing, and runtime mini-notation rhythm parsing.
- Built the **Sample Workshop & persistent SQLite WAV library**, scoped musical intent & local RAG retrieval, 5 full-form arrangement recipes with Chromium runtime evidence, and resizable studio UX improvements.
