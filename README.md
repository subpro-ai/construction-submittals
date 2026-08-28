# SubPro

**Submittal automation for construction teams.** Spec book in, drafted submittal
log and submittal packages out.

[**sub-pro-ai.com**](https://sub-pro-ai.com/?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_top)
· [How it works](https://sub-pro-ai.com/how-subpro-works?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_how)
· [Send one spec book](https://sub-pro-ai.com/build-my-log?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_cta)

---

## Interactive demo

[**Click through the product**](https://subpro-ai.github.io/construction-submittals/demo/) - six real screens, from the project manual
to the assembled submittal packages. No sign-up.

## What this repository is

Two things:

1. **Open reference material** for anyone who works submittals, free to use and
   share under CC BY 4.0. No sign-up, no email wall.
2. **A description of SubPro**, the commercial product these references came out of.

The product itself is closed source. The reference material is not, because the
hard part of submittals was never the secret sauce. It was the reading.

## Open reference material

| Document | What it covers |
|---|---|
| [Spec-to-submittal checklist](reference/spec-to-submittal-checklist.md) | The six phases from receiving a project manual to a clean handoff |
| [Submittal types](reference/submittal-types.md) | Plain-language definitions of what a specification actually asks you to submit |

An Excel version of the checklist is at
[sub-pro-ai.com/spec-to-submittal-checklist](https://sub-pro-ai.com/spec-to-submittal-checklist?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_checklist),
and a formatted submittal log template is at
[sub-pro-ai.com/submittal-log-template](https://sub-pro-ai.com/submittal-log-template?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_template).
Both are ungated.

## What SubPro does

From a project's spec book, SubPro:

- **Drafts the submittal log.** One row per required submittal, grouped by CSI
  division, with the specified manufacturers and products on every row.
- **Cites the source page.** Every row links back to the page it came from. Click
  it and the built-in viewer jumps there with the cited text highlighted.
- **Assembles the submittal packages.** Transmittal cover rendered on your own
  company form, with the manufacturer cut sheets merged into one PDF.
- **Emails and tracks the response.** Send from the app, then follow each submittal
  through approved, approved as noted, revise and resubmit, or rejected.
- **Builds a front-loaded schedule.** Each row gets its own submit-by date in
  construction order, with procurement drop-dead warnings.
- **Diffs addenda book against book.** Unchanged sections carry their rows over
  verbatim, so a revision does not churn work you already reviewed.
- **Answers questions about the book.** Plain-language chat scoped to the spec book
  or the log, with citations that jump to the page or the row.

Exports Excel and CSV that import into the platform your project already runs on.

## What SubPro does not do

Worth stating plainly, because this category oversells constantly:

- It **does not replace your system of record.** Keep the project platform you
  already run. SubPro hands off to it.
- It **does not claim a complete or perfect read** of a project manual. Every row is
  meant to be reviewed, and the app flags what it is unsure of rather than hiding it.
- It **is not autonomous.** SubPro drafts. People decide.

## How it is delivered

Windows desktop application with cloud processing. The spec book PDF stays on your
own machine; cloud processing is process-and-release.

## Who it is for

Submittal coordinators, project engineers, and project managers at specialty
subcontractors and small-to-mid general contractors. The trades that live in PART 2:
mechanical, electrical, fire protection, glazing, doors and hardware.

## Elsewhere

- Website: [sub-pro-ai.com](https://sub-pro-ai.com/?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_elsewhere)
- Hugging Face: [Space](https://huggingface.co/spaces/Pro-AI-Training/subpro-submittal-automation)
- Glossary: [sub-pro-ai.com/glossary](https://sub-pro-ai.com/glossary?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_glossary)
- Common questions: [sub-pro-ai.com/answers](https://sub-pro-ai.com/answers?utm_source=github&utm_medium=repo&utm_campaign=oss&utm_content=readme_answers)

## License

Reference material in `reference/` and the page in `docs/` are licensed
[CC BY 4.0](LICENSE). Use them, adapt them, put them in your own company handbook.
Attribution back to sub-pro-ai.com is all that is asked.

The SubPro name, logo, and product are not covered by that license.
