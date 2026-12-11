# pharm-study

A Claude plugin that turns lecture recordings into complete, exam-ready study notes.

Give it a lecture transcript (plus slides or a textbook if you have them), and it produces:

- **A complete study-note PDF**: reordered to follow the textbook or slides, with filler words removed and nothing from the lecture left out
- **Practice questions**: multiple choice, short answer and essay, with tricky distractors and an answer key at the end
- **Fact-check boxes**: anything that conflicts with the textbook, or that was unclear in the recording, is flagged with a timestamp so you can re-listen
- **Textbook marking** (optional): highlights and red underlines added to the textbook PDF, based on what was actually covered in class
- **A Whisper prompt for the next lecture**: a list of upcoming terms that improves the next transcription

It was built for Korean pharmacy courses (pharmacology, biochemistry, immunology, pathophysiology and others), so the notes are written in Korean. The workflow itself (transcript → outline → notes → fact-check → practice questions → coverage check) works for any lecture-heavy subject.

## Why

Most AI study tools write short, generic summaries. Students in subjects that rely on memorization need the opposite: notes that cover everything the lecturer said, follow the textbook's structure, separate what was emphasized from what wasn't, and come with practice in the same format as the real exam.

## Install

1. Download this repository as a ZIP.
2. In Claude, upload it as a plugin (or copy `skills/pharm-lecture-notes` into your skills folder in Claude Code).
3. Ask something like "이번 주 약리학 녹음 정리해줘" ("summarize this week's pharmacology recording") and attach the transcript.

## Inputs

| Input | Required | Used for |
|---|---|---|
| Transcript (`.txt`, `.srt`, `.docx`, `.hwp`) | Yes | Lecture content (Buzz/Whisper and Clova Note transcripts supported) |
| Lecture slides (PPT/PDF) | No | Section order, checking terms and numbers |
| Textbook PDF (text or scanned) | No | Section numbers, page references, textbook marking |

## Per-subject rules

Copy `skills/pharm-lecture-notes/references/subjects/_template.md` to `<subject>.md` and fill it in: question formats, topics that come up often, what to skip, and common mistakes. The skill reads this file first and adjusts the notes and practice questions to fit.

Please don't commit past exam papers, lecture materials or instructors' names to this file.

## Structure

```
.claude-plugin/plugin.json
skills/pharm-lecture-notes/
├── SKILL.md                      # main workflow
├── assets/cover.html             # cover template
├── assets/body.css               # note styles
└── references/
    ├── textbook-marking.md       # textbook highlight/underline procedure
    └── subjects/_template.md     # per-subject rules template
```

To show a logo on the cover, add your own image as `assets/logo.png`.

## License

MIT
