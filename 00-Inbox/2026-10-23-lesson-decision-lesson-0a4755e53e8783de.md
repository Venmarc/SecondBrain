# Decision needed: lesson destination

Candidate: **Rule:** docx XML surgery broke files twice in the dedup pass. (1) Neutering paragraphs by replacing everything up to the first <w:p> with a bare <w:p> deleted nested structure opening tags (v:textbox / w:txbxContent) whose closing tags live in the next </w:p>-split piece -> mismatched-tag XML (5 files). (2) Prepending the Incomplete marker paragraph before the <?xml?> declaration invalidated the document (180 files). Working fix: text-only edits — empty every <w:t>...</w:t> content and keep all tags; insert new paragraphs after the <w:body> tag, never before the XML declaration. Verify every rewritten zip with testzip + minidom parse and roll back original bytes on failure. Recovery: restore whole tree from verified pre-dedup backup and re-run the deterministic pipeline.

Reason: Clef classification

Evidence: `exams-dedup-2026-10-23`

Options:
- `resource:03-Resources/Tools/Hermes-Provider-Bridge-Runbook.md` — Resource: 03-Resources/Tools/Hermes-Provider-Bridge-Runbook.md
- `resource:03-Resources/Code-Snippets/Supabase/Git-Recovery-Power-Loss.md` — Resource: 03-Resources/Code-Snippets/Supabase/Git-Recovery-Power-Loss.md
- `resource:03-Resources/Principles/02-Agent-Document-Principles.md` — Resource: 03-Resources/Principles/02-Agent-Document-Principles.md
- `resource:03-Resources/Skills/Back-Button-Hierarchy.md` — Resource: 03-Resources/Skills/Back-Button-Hierarchy.md
- `resource:03-Resources/Skills/Settings-Preview-Then-Save.md` — Resource: 03-Resources/Skills/Settings-Preview-Then-Save.md
- `resource:03-Resources/Tools/Effects_Glossary.md` — Resource: 03-Resources/Tools/Effects_Glossary.md
- `area:02-Areas/Content-Creation/X-Account-Growth-Playbook.md` — Area: 02-Areas/Content-Creation/X-Account-Growth-Playbook.md
- `area:02-Areas/Content-Creation/X-Account-Sucks-Has-Potential.md` — Area: 02-Areas/Content-Creation/X-Account-Sucks-Has-Potential.md
- `area:02-Areas/Content-Creation/X-Algorithm-Ranking-Signals.md` — Area: 02-Areas/Content-Creation/X-Algorithm-Ranking-Signals.md
- `guardrail` — Engineering guardrail: add or update a check

Recommended action: choose one existing destination, then run `lesson-loop resolve lesson-0a4755e53e8783de --destination <relative-vault-path>`.

Extraction ID: `lesson-0a4755e53e8783de`
