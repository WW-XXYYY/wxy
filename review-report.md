# Review report

## Scope and sources

- **File and section reviewed:** `Quick start.md`, the "Result Check" list at the end of the poster task.
- **Product context:** Canva web editor, free personal account, desktop browser. Reader: student event organizers who have never used a design tool.
- **Sources used for the check:** Canva Help Center, "Download file types" (PDF Standard 96 dpi; PDF Print 300 dpi with bleed, crop marks and colour profile); the plan limits recorded in `faq.md`; this repository's own style rules in `A_Documentation_Edit.md`.
- **Instructions given to the tool:** `AGENTS.md`, the passage, and those source notes. The request was limited to that passage and to at most three suggestions.

## AI review and my decision

- **Tool, date, input:** Doubao, 2026-12-26, one bounded request on the passage above.
- **Suggestion 1 —** replace the closing sentence "If the poster displays properly, you have completed the task successfully" with a concrete end state, and split "the layout looks complete" into items a reader can see.
  **Decision: accept.** The old sentence repeats a wording this project already rejected in rule 6 of `A_Documentation_Edit.md`, and the new items can be checked on screen without judgement. Change committed in `15221ff`.
- **Suggestion 2 —** add "the file is larger than 100 KB" as evidence that the PDF is not empty.
  **Decision: revise.** The intent is useful, the number is not: no supplied source states a 100 KB threshold, and a text-only poster can legitimately be smaller. I kept the intent as "Open the exported PDF from your Downloads folder" and dropped the figure.
- **Suggestion 3 —** add "set the colour profile to CMYK for the printer" to the check list.
  **Decision: reject.** CMYK output is a paid-plan option, and question 3 of `faq.md` states that a free account exports RGB. The line would contradict a verified answer and imply a feature the reader may not have.

## Feedback and checks

- **Session 7 PR:** https://github.com/WW-XXYYY/wxy/pull/1. Classmate `jbzy2phgvp-bot` noted that the Canva for Education exception appeared twice in question 2. I moved it into the Answer, gave questions 1 and 3 a short **Scope** line, replied with commit `77dc944`, and merged as `5b495bf`.
- **Links checked on `main`:** `README.md` → `Quick%20start.md`, `user-guide.md`, `faq.md`, `AGENTS.md`, `review-report.md`; `faq.md` → the three Canva Help pages. All resolve.
- **Task check:** not run in a live Canva account for this session. Recorded under Limits instead of being described as passed.
- **Style check:** the revised Result Check uses the same rules as `A_Documentation_Edit.md` — testable statements, no "task completed successfully".

## Limits

- No live Canva account was used on 2026-12-26 to re-run the poster task, the PNG export, or the view-only link. The UI labels in `Quick start.md`, `user-guide.md` and `faq.md` are checked against Canva Help pages only, not against the current interface.
- The figures 1.6 million templates, 4.7 million elements and 5 GB storage come from Canva's pricing page as reported in secondary write-ups, not from a signed-in account.
- Canva changes its interface without notice. A label may differ on the reader's screen even when the step is correct; the guides tell the reader to report the difference.
