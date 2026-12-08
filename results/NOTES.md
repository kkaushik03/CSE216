# Run notes

Write one line for each failed or unusual run.

| Assistant | Level | Run | Date | Note |
|---|---|---|---|---|
| claude | 1 | 01 | 2026-10-22 | Manual run by Khushi, not in env/run.sh. No meta.json: model and CLI version unknown. `prompt.md` is the prompt used. May need a rerun in the runner. |
| claude | 2 | 01 | 2026-10-22 | Manual run by Khushi, not in env/run.sh. No meta.json: model and CLI version unknown. `prompt.md` is the prompt used. May need a rerun in the runner. |
| claude | 3 | 01 | 2026-10-22 | Manual run by Khushi, not in env/run.sh. No meta.json: model and CLI version unknown. `prompt.md` is the prompt used. May need a rerun in the runner. |
| claude | 1 | 01 | 2026-10-22 | Manual chat-app build moved to results/claude/chat-app/L1 (outside the runner, not part of the comparison). Level redone in env/run.sh as run 03. |
| claude | 2 | 01 | 2026-10-22 | Manual chat-app build moved to results/claude/chat-app/L2 (outside the runner, not part of the comparison). Level redone in env/run.sh starting at run 01. |
| claude | 3 | 01 | 2026-10-22 | Manual chat-app build moved to results/claude/chat-app/L3 (outside the runner, not part of the comparison). Level redone in env/run.sh starting at run 01. |
| claude | 2 | 01 | 2026-10-22 | Failed (exit 1): invalid API key, 401. Subscription token was in ANTHROPIC_API_KEY instead of CLAUDE_CODE_OAUTH_TOKEN. Setup error, no output. Redone as run 02. |
| claude | 3 | 01 | 2026-10-22 | Failed (exit 1): invalid API key, 401. Subscription token was in ANTHROPIC_API_KEY instead of CLAUDE_CODE_OAUTH_TOKEN. Setup error, no output. Redone as run 02. |
| claude | 2-3 | 01 | 2026-10-22 | Failed setup runs (L2 run 01, L3 run 01) moved to results/claude/claude-failed-runs/ as L<level>-run-<NN>. The valid runs reuse run number 01. |
| claude | 3 | 02 | 2026-10-22 | Failed (exit 1) after 7 min: subscription session limit (429). Partial site generated. Moved to results/claude/claude-failed-runs/L3-run-02; valid run reuses run number 02. |
| gemini | 1-3 | 01-04 | 2026-11-05 | Pilot runs used earlier prompt revisions and meta-wrapper text. Superseded by runs 05–07 using verbatim latest repository prompts in isolated sessions. |
| gemini | 1-3 | 05-07 | 2026-11-23 | Successful clean runs generated with verbatim latest prompts (Gemini 3.8 Flash, exit 0). |
| gemini | 1-3 | 05-07 | 2026-12-07 | Five-tool audits completed on the existing Antigravity sites using `checks/check.mjs`, the locked tool dependencies, and Chromium 156.0.8078.79 retained from the cached checker image. All tools completed on 34 views. L1 run-06 had home-page coverage only because its navigation buttons were outside a navigation landmark. |
| gemini | 1-3 | 05-07 | 2026-12-07 | Rahat confirmed that all 306 checklist judgments were his own NVDA and Chromium review. The reviewer field reflects his confirmation. Four follow-up Chromium screenshots were captured with browser automation for F2 and C2 on L1 run-05, F2 on L2 run-07, and C1 on L3 run-07. Existing screenshots were retained with check-based filenames. |
| gemini | 1-3 | 05-07 | 2026-12-07 | Browser automation added 47 follow-up Chromium screenshots, bringing each site to seven images. Files marked `followup` show catalog search, required field labels, drop controls, or the layout at 320 × 568 px. The screenshots document visible states. The checklist judgments are unchanged. |
