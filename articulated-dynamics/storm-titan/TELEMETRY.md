# Autonomous Benchmark Telemetry (first passing attempt): articulated-dynamics/storm-titan

> Autonomous evaluation under hardened Unobstructed Viewport specification enforcement.

---

## 📊 Leaderboard & Telemetry Matrix

| Model | Developer Harness | Effort | Protocol | Attempts | Verification | Wall-Clock | Turns | Tool Calls | Input Tokens | Cached Tokens | Thinking Tokens | Output Tokens | Code Size | LOC | SHA-256 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Codex GPT 6.2 Astra (Max)** | Codex CLI 0.170.0 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 3130.5s | 98 | 92 | 12,052,546 | 11,854,592 | 49,812 | 115,642 | 116,144 B | 2,106 | `92f55d9afcb5...` |
| **Codex GPT 6.3 Astra (Max)** | Codex CLI 0.177.3 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 1663.8s | 105 | 90 | 10,878,964 | 10,745,472 | 12,558 | 63,316 | 89,560 B | 1,891 | `4f98fbc766e5...` |
| **Codex GPT 6.2 Sol (Max)** | Codex CLI 0.170.0 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 2570.8s | 44 | 39 | 6,094,254 | 5,905,152 | 37,254 | 106,754 | 129,810 B | 2,982 | `e66eb5775e8a...` |
| **Claude Fable 5.2 (Max)** | Claude Code 2.1.325 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 7666.2s | 117 | 114 | 154 | 27,385,762 | 541,019 | 697,996 | 176,035 B | 2,552 | `fefa9dac5220...` |
| **Claude Opus 5.6 (Max)** | Claude Code 2.1.356 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 6922.1s | 250 | 245 | 302 | 30,587,042 | 386,466 | 674,589 | 257,894 B | 3,139 | `874b11a74d5c...` |
| **Claude Opus 5.5 (Max)** | Claude Code 2.1.325 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 6208.8s | 142 | 140 | 252 | 53,068,313 | 448,229 | 624,354 | 200,568 B | 3,954 | `08729dbd34a9...` |
| **Claude Sonnet 5.6 (Max)** | Claude Code 2.1.356 | `Max` | v1.1 | 1 | **PASS (100.0%)** | 5592.4s | 398 | 394 | 490 | 46,048,792 | 438,699 | 665,869 | 206,015 B | 4,720 | `12f3a27b271c...` |
| **Gemini 4 Hydrogen (XHigh)** | Antigravity CLI 1.5.12 | `XHigh` | v1.1 | 1 | **PASS (100.0%)** | 1255.7s | 53 | 52 | 378,377 | 11,360,961 | 74,581 | 260,806 | 166,080 B | 4,419 | `046696aa1594...` |
| **GLM 5.4 (Max)** | ZCode CLI 0.18.0 | `Max` | v1.1 | 2 | **PASS (100.0%)** | 12936.0s | 232 | 432 | 1,155,798 | 113,018,624 | N/A | 805,943 | 178,518 B | 2,934 | `a388b72b5e4b...` |
| **Gemini 4 Neon (XHigh)** | Antigravity CLI 1.5.12 | `XHigh` | v1.1 | 1 | **PASS (100.0%)** | 1936.1s | 59 | 58 | 381,467 | 13,286,404 | 73,758 | 240,075 | 241,842 B | 6,101 | `2068e7c0b494...` |

---

## 🔬 Methodology & Enforced Constraints

- **Benchmark ID**: `articulated-dynamics/storm-titan`
- **Protocol**: Autonomous, first passing attempt (zero human-in-the-loop, sandboxed). Each row lists the protocol version it ran under; compare only rows with the same version. See PROTOCOL.md; failed attempts are re-run, not published, and **Attempts** counts every launch including failed ones.
- **Effort**: reasoning effort is not equal across models (see PROTOCOL.md, Known confounds).
- **Token and turn columns** are counted differently by each harness; compare them only within one harness.
- **Unobstructed Viewport Constraint**: Strict negative constraint forbidding extraneous headers, mastheads, annotation overlays, and phase description panels. Viewport contains exclusively Three.js canvas, center countdown, and bottom dock.
