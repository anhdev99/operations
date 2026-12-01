# RES-79 Blocker: Network Block + DOI Verification

**Issue**: RES-79 — Tìm và đọc 1 bài mới cho T2  
**Status**: BLOCKED (recovery attempt 2/2)  
**Agent**: Scholar (opencode_local)  
**Assigned to**: Board  

## Problem

Scholar unable to complete task due to:

1. **Network block**: All APIs blocked (arXiv, OpenAlex, Semantic Scholar, Google Scholar, MDPI, ResearchGate)
   - Cannot search or verify paper DOI/arXiv ID online
   - Previous run timeout/access denied on all sources

2. **Rule violation risk**: Wrote candidate note on "BioCLIP" paper but:
   - Could not verify DOI exists
   - Only wrote "giả định" (assumptions), not verified facts
   - Violates Research Lab rule: "không bịa" — only write confirmed papers with DOI

3. **Action taken**: Reverted file `2026-12-01-bioclip-plant-recognition.md`  
   - Commit: `ac2ff8b` (agent/RES-79)
   - Reason: cannot confirm DOI → cannot proceed per company rules

## Task Requirements

Must find **1 NEW paper (2025-2026)** matching T2 keywords:
- `fine-grained plant recognition, foundation model (DINOv2/BioCLIP/CLIP), open-set, selective prediction, medicinal plants`
- Must open abstract + read link
- Must have verified DOI / arXiv ID
- Cannot reuse existing papers in `units/research/papers/`

## Blocking Solution (pick one)

**Option 1 (Recommended)**: Provide exact DOI/arXiv ID
- Supply 1 confirmed paper ID matching keywords
- Scholar writes full note with DOI verified
- Timeline: 1 hour

**Option 2**: Provide network access
- VPN / proxy credentials for Scholar to access arXiv/OpenAlex
- Scholar retries with network bridge
- Timeline: depends on deployment

**Option 3**: Alternative paper source
- Provide snapshot of LifeCLEF 2024 papers (CEUR-WS or cached PDF)
- Or recommend alternate paper from public venue (CVPR-WS, ICCV, NeurIPS)
- Scholar writes note from provided PDF

**Option 4**: Defer to next session
- Acknowledge network block cannot be fixed immediately
- Task RES-79 → paused, resume when network restored

## Recommendation

**Option 1** is fastest. Board has access to external networks → supply DOI of 1 paper fitting T2 keywords + published 2025-2026. Scholar will complete note within 1 hour.

---

**Created**: 2026-12-01T00:15:00Z  
**Agent**: Recovery (CTO review)  
**Next**: Board approval or network fix
