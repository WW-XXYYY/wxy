# Project: Canva

## 1. Project definition

| Item               | Choice                                                                                                                                                                           |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Product / platform | Canva · web (free plan, canva.com)                                                                                                                                               |
| Reader             | Student event organizers: undergraduates who run club events and society nights, use social media daily, have never used design software, and work on a shared laptop in a hurry |
| Tasks              | 1. Create an event poster from a template<br>2. Resize the poster into a social post<br>3. Export the poster as a PDF and share a view-only link                                 |

**Why these three tasks.** An event organizer usually needs one poster for print, one smaller version for WeChat or Instagram, and a file to send to a printer or a club advisor. The three tasks follow that real sequence and stay inside what a free Canva account can do: no paid elements, no brand kit, no team collaboration. Templates are the entry point because a non-designer needs a working layout before learning panels and layers.

**Scope**

- In scope: template selection, text and image replacement, page resize, PDF export, view-only sharing.
- Out of scope: Canva Pro features (Brand Kit, Magic Studio, background remover), video, websites, printing orders, team folders.
- Success for the reader: a finished poster, a matching social post, and a PDF that opens on another computer, all done in one sitting without asking a designer.

## 2. Document plan

| #   | Document            | Question it answers                                                       | Length            | Status                     |
| --- | ------------------- | ------------------------------------------------------------------------- | ----------------- | -------------------------- |
| 1   | `README.md`         | What is the project, and which page do I need?                            | 250 words         | done                       |
| 2   | `Quick start.md`    | How do I create a poster from a template and export it as a PDF?          | 250 words         | done, reviewed 2026-12-26  |
| 3   | `user-guide.md`     | How do I export a social version and send a view-only link?               | 450 words         | done                       |
| 4   | `faq.md`            | Do I need Pro, can I resize, which PDF should I send?                     | 3 answers         | done, merged in PR #1      |
| 5   | `AGENTS.md`         | What may an AI editor change in this project, and what must it leave?     | 9 rules           | done                       |
| 6   | `review-report.md`  | What was reviewed, decided, checked, and left untested?                   | 4 sections        | done                       |

**Structure of each task page.** Purpose and when to use it → what you need before you start → numbered steps → result check → one short troubleshooting note. Readers can enter at any page; each page repeats the two or three prerequisites it needs instead of sending the reader back to a previous page.

**Content rules carried over from the Chapter 2 edit** (see `A_Documentation_Edit.md`): imperative steps, one verb per control type (click a button, select an option), exact UI labels in quotes, optional actions marked "(Optional)", results written as testable checks instead of "the task is completed successfully". Screenshots are cropped to the area under discussion and captioned with the step number.

**Test plan.** Each page should be run in a free account while doing the task, then re-run by one classmate who has never opened Canva; any step where the tester hesitates gets rewritten. The poster task and the sharing task have not yet been run in a live account after the Session 8 revision, which is recorded under Limits in `review-report.md`.

## 3. Tool choice

Canva is chosen because its template-first editor lets a non-designer produce a printable poster in one sitting, and the same file can be resized and exported without leaving the browser. GitHub is used only to host and version the documentation: Markdown keeps every page reviewable in a pull request, and `A_Documentation_Edit.md` keeps the earlier tutorial as evidence of the writing standard. Word or Google Docs would have been simpler to type in, but neither shows a reader the change history of a page nor lets a classmate comment on a single line.

## 4. Repository layout

```
wxy/
├── README.md                project, document plan, navigation
├── Quick start.md           core task: poster from a template, PDF export
├── user-guide.md            related tasks: PNG for social, view-only link
├── faq.md                   three answers with sources and scope
├── AGENTS.md                instructions for an AI editor
├── review-report.md         AI review, decisions, checks, limits
├── A_Documentation_Edit.md  six style rules and the revised Chapter 2 guide
├── Practice.md              the original Chapter 2 tutorial
├── Project Proposal Canva.md
└── canvaproject.zip         earlier project bundle
```

## 5. Remaining checks

1.  run the Quick start and the user guide once in a live free account, and record the result in `review-report.md`.
2.  correct any interface label that moved, then re-check the five links in section 6.
3.  add a screenshot to an `assets/` folder only when a step genuinely needs one; the current pages are written to work without images.

## 6. Navigation

- [Quick start: create a student event poster](Quick%20start.md)
- [User guide: a social version and a view-only link](user-guide.md)
- [FAQ: three short answers about accounts, resizing and PDF export](faq.md)
- [AGENTS.md: AI editing instructions](AGENTS.md)
- [Review report: AI review, decisions, checks and limits](review-report.md)

Reference: Canva Help Center — Create a design (https://www.canva.com/help/create-designs/)
I placed prerequisites at the start so readers can confirm they meet all requirements before beginning.
I added a result check section to help users verify whether they finished the task correctly.
