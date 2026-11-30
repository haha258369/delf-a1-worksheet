---
name: french-exam-worksheet
description: >-
  End-to-end multi-subagent pipeline to transform a French DELF/DALF exam PDF and official audio links
  into an English-friendly interactive 3-mode HTML worksheet (Student, Self-Study, Teacher with AES-GCM key
  & CSV grading), a Vietnamese sentence-by-sentence teaching guide (.md), a 3:4 split editorial art poster,
  and automatically publish to GitHub Pages with a live-linked README.md.
---

# French Exam Interactive Worksheet & GitHub Publisher

Use this skill whenever the user provides a French exam (DELF/DALF PDF, official France Éducation International URL, or files in `1-input/`) and wants:
1. A **3-mode interactive HTML worksheet** (`index.html` Student, `co-dap-an/index.html` Self-Study, `gv/index.html` Teacher).
2. A **Vietnamese teaching guide `.md`** for video recording.
3. **Editorial artwork** (hero cover, section banners, and a separate 3:4 split editorial art poster).
4. **Automatic GitHub push & GitHub Pages publish** + `README.md` with all 3 live URLs.

---

## Standardized Input & Output Folder Tree

```text
<project-root>/
├── 1-input/                          # User drops raw inputs here
│   ├── exam.pdf                      # Official exam PDF (e.g. DELF A1/A2/B1)
│   ├── audio-links.txt               # Official FEI page URL or direct MP3 links
│   ├── poster-ref.jpg                # (Optional) Image 2 visual reference for 3:4 split poster
│   └── audio/                        # (Optional) Downloaded official .mp3 files (ex1.mp3...)
├── INSTRUCTION.md                    # User guide for preparing inputs & invoking this skill
├── README.md                         # Auto-generated with live GitHub Pages links (Student/Self-Study/Teacher)
├── <Exam>-Teaching-Guide-VI.md       # Vietnamese sentence-by-sentence, vocab & grammar guide
├── editorial-poster.jpg              # Separate 3:4 split editorial art poster
├── fonts.css                         # Shared typography (Anton, Pacifico, Amatic SC, Be Vietnam Pro)
├── img/                              # Hero cover, 3 section banners, and cropped PDF diagrams
├── index.html                        # 1. Student Edition (encrypted key, #r= submission, no transcripts)
├── co-dap-an/
│   └── index.html                    # 2. Self-Study Edition (open: key, answers & transcripts visible)
└── gv/
    └── index.html                    # 3. Teacher Edition (AES-GCM key, #gv= unlock, Collect Results, CSV)
```

---

## Mandatory Rules

1. **NO Browser TTS (`speechSynthesis`):** Never use browser text-to-speech for French audio. Always link directly to the official France Éducation International audio URL from `1-input/audio-links.txt` (or `<audio controls src="audio/exN.mp3">` if local MP3s are provided in `1-input/audio/`).
2. **Always Generate All 3 Worksheet Modes:**
   - `index.html` (**Student**): AES-GCM encrypted `wskey`, transcripts hidden, **Send to Teacher** (`#r=` deflate+base64url link + Copy + Email + QR).
   - `co-dap-an/index.html` (**Self-Study**): `open:<base64url(JSON(K))>` in `wskey`, answers & transcripts unlocked.
   - `gv/index.html` (**Teacher**): `D.gv = true`, AES-GCM encrypted `wskey` including bilingual `note_en`/`note_vi` & `_p_*` (`en`/`vi`) teaching notes with a **🇬🇧 EN / 🇻🇳 VI / 🇬🇧🇻🇳 Both** language switcher in the mode bar, `#gv=<KEY>` unlock, **Collect Results** modal (batch-grade pasted `#r=` links + **Export CSV**).
3. **English-Friendly UI:** Include `EN Helpers: ON/OFF` toggle with English translations/clues for every exercise & question.

---

## Multi-Subagent Execution Workflow

Run **Stages 1–3 in parallel** using `invoke_subagent`, then run **Stage 4** to assemble, encrypt, and publish:

### Subagent 1: Exam Extractor & Diagram Cropper (`research` or `self`)
- **Role:** `Exam Content Extractor`
- **Task:**
  1. Read `1-input/*.pdf` using `pymupdf` (`fitz`) to extract all sections, exercises, questions, point values, and options.
  2. Render pages containing visual questions/maps/diagrams and crop clean PNGs into `img/` (e.g., `co-ex4-images.png`, `ce-ex2-plan.png`).
  3. Search or read `1-input/audio-links.txt` for official audio URLs and transcripts.
  4. Return structured JSON/markdown of all questions and cropped image paths.

### Subagent 2: Editorial Illustrator (`image-generator`)
- **Role:** `Editorial Poster & Banner Artist`
- **Task:**
  1. Generate `img/s01-cover.jpg` (16:9 golden-hour French editorial scene) and 3 section banners (`img/banner-listening.jpg`, `img/banner-reading.jpg`, `img/banner-writing.jpg`) in palette `#EFEBDD`, `#1B3346`, `#3F6E8C`, `#E3A740`, `#D9663A` with zero text.
  2. Using `img/s01-cover.jpg` as **Image 1** and `1-input/poster-ref.*` (if provided) as **Image 2**, generate a **vertical 3:4 split editorial art poster** (50% top source photo / 50% bottom risograph geometric figurative interpretation on warm ivory paper, registration crosses, palette strip, circular arc, no copied motifs from Image 2) and save to `editorial-poster.jpg`.

### Subagent 3: Vietnamese Teaching Guide Author (`self`)
- **Role:** `Vietnamese French-Teaching Author`
- **Task:**
  1. Write `<Exam>-Teaching-Guide-VI.md` in Vietnamese for video recording on the worksheet.
  2. Include: video-recording tips, full transcripts + Vietnamese translations, question-by-question breakdown (keywords + common traps), **Vocabulaire** & **Grammaire** tables in Vietnamese, and Writing model answers + grading rubric.

### Subagent 4: 3-Mode Builder & GitHub Publisher (`self` / Coordinator)
- **Role:** `Worksheet Builder & Publisher`
- **Task:**
  1. Generate `index.html`, `co-dap-an/index.html`, and `gv/index.html` with a fresh 256-bit AES-GCM key (`TEACHER_KEY`).
  2. Verify `fonts.css` and `img/` paths (`""` for root `index.html`, `"../"` for `co-dap-an/` and `gv/`).
  3. Copy any MP3s from `1-input/audio/` to `audio/` if present.
  4. Write `README.md` with the 3 live GitHub Pages URLs (including the `#gv=<TEACHER_KEY>` teacher link).
  5. Run `git init -b main` (if needed), `git add .`, `git commit`, `gh repo create <repo-name> --public --source=. --remote=origin --push` (or `git push`), and enable GitHub Pages via `gh api -X POST repos/<owner>/<repo>/pages -f "source[branch]=main" -f "source[path]=/"`.
  6. Report all 3 live URLs, the Teacher Key, and file links to the user.
