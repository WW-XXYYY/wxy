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

| #   | Document (in `docs/`) | Question it answers                                             | Length             | Status             |
| --- | --------------------- | --------------------------------------------------------------- | ------------------ | ------------------ |
| 1   | `index.md`            | What can I do with this guide, and which page do I need?        | 250 words          | done (this README) |
| 2   | `create-poster.md`    | How do I get from a blank account to a poster with my own text? | 700–900 words      | drafting           |
| 3   | `resize-and-post.md`  | How do I turn the poster into a post for WeChat or Instagram?   | 500–600 words      | planned            |
| 4   | `export-and-share.md` | How do I hand the poster to a printer or a club advisor?        | 450–550 words      | planned            |
| 5   | `troubleshooting.md`  | Why is my text overflowing, or my PDF blurry?                   | 300–400 words, FAQ | planned            |

**Structure of each task page.** Purpose and when to use it → what you need before you start → numbered steps → result check → one short troubleshooting note. Readers can enter at any page; each page repeats the two or three prerequisites it needs instead of sending the reader back to a previous page.

**Content rules carried over from the Chapter 2 edit** (see `practice/documentation-edit.md`): imperative steps, one verb per control type (click a button, select an option), exact UI labels in quotes, optional actions marked "(Optional)", results written as testable checks instead of "the task is completed successfully". Screenshots are cropped to the area under discussion and captioned with the step number.

**Test plan.** Each page is written against a free account while doing the task, then re-run by one classmate who has never opened Canva. Any step where the tester hesitates gets rewritten before the page is marked done.

## 3. Tool choice

Canva is chosen because its template-first editor lets a non-designer produce a printable poster in one sitting, and the same file can be resized and exported without leaving the browser. GitHub is used only to host and version the documentation: Markdown keeps every page reviewable in a pull request, and `practice/` keeps the earlier tutorial as evidence of the writing standard. Word or Google Docs would have been simpler to type in, but neither shows a reader the change history of a page nor lets a classmate comment on a single line.

## 4. Repository layout

```
canva-final-project/
├── README.md                 proposal, document plan, tool rationale
├── docs/                     task pages, one file per task (planned)
│   ├── create-poster.md
│   ├── resize-and-post.md
│   ├── export-and-share.md
│   └── troubleshooting.md
└── practice/                 earlier GitHub tutorial, kept unchanged
    ├── chapter2-create-private-repo.md
    └── documentation-edit.md
```

## 5. Next steps

1.  write `docs/create-poster.md` and test it on a free account with a real club event.
2.  add the resize and export pages, then run the three pages end to end as one workflow.
3.  collect tester notes and freeze screenshots so the pages match the current Canva interface.

## 6. Navigation

- [Quick start: create a student event poster](Quick%20start.md)
- [FAQ: three short answers about accounts, resizing and PDF export](faq.md)

Reference: Canva Help Center — Create a design (https://www.canva.com/help/create-designs/)
I placed prerequisites at the start so readers can confirm they meet all requirements before beginning.
I added a result check section to help users verify whether they finished the task correctly.
