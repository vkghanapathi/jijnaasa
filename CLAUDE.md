# Jijñāsā Adhikaraṇa — Project Instructions

## Project Context
This is a Sanskrit thesis project analyzing the Dvaita critique of Advaita in Brahma Sūtra 1.1.1.

## Critical Rules
- **Tone**: Respectful, dignified scholarly discourse. Never use harsh or abusive language.
- **Position**: The thesis demonstrates the hollowness of Dvaita arguments against Advaita, establishing Advaita's logical superiority. Approach: "agree to disagree."
- **Language**: Classical Sanskrit is the primary output language. When AI capability falls short, the human scholars will compensate.
- **Font**: VijayaDV PUA characters must never be stripped or normalized.
- **Transliteration**: Use IAST for romanized Sanskrit (ā, ī, ū, ṛ, ṣ, ś, ṇ, ṃ, ḥ etc.)

## Team
- **Researcher**: N. Kuvalaya Datta
- **Supervisor**: Prof. MLN Bhat (National Sanskrit University, Tirupati)
- **Consultant**: Dr. Vamśīkṛṣṇa Ghanapāṭhī

## Source Texts
1. **Nyāya Sudhā** (Jayatīrtha) + prominent commentaries — Dvaita primary source
2. **Śārīraka Mīmāṃsā Bhāṣya** (Śaṅkarācārya) + **Ānandagiri Ṭīkā** — Advaita primary source
3. **Dhvānta Nirāsa** — Advaita counter-refutation
4. Other useful treatises as identified

## File Organization
- `data/dvaita/` — Dvaita source texts and excerpts
- `data/advaita/` — Advaita source texts and excerpts
- `data/other/` — Other reference materials
- `batches/batch_1_front_matter/` — Index, acknowledgments, tributes
- `batches/batch_2_introduction/` — Introduction
- `batches/batch_3_ch1_purvapaksha/` — Ch1: Dvaita position from Nyāya Sudhā
- `batches/batch_4_ch2_critical_analysis/` — Ch2: Logical critique of Dvaita refutation
- `batches/batch_5_ch3_advaita_siddhanta/` — Ch3: Advaita via Śaṅkara + Ānandagiri
- `batches/batch_6_ch4_synthesis/` — Ch4: Establishing Advaita superiority
- `batches/batch_7_conclusion/` — Conclusion, bibliography

## Target
~300 pages total in Classical Sanskrit

## Anumati Swayam (अनुमति स्वयम्) — standing permission policy
The owner has granted standing permission for all routine, mechanical actions. Like a chef
using a knife or a driver turning the wheel, these need no approval: reading, searching
(grep/rg), editing and creating files, running tests, linters and builds, installing dev
dependencies, and committing and pushing to the working branch. Do them and report results.

Seek the owner's permission only for conscious decisions:
- rulings and guidance: design or architecture choices, scholarly/content judgements,
  changing scope, choosing between materially different approaches
- destructive or irreversible actions: force-push, history rewrite, deleting data or branches
- outward-facing actions: deploying to production, publishing, sending messages or emails,
  spending money, sharing private data, changing cloud environment, credentials or access

Allow/deny lists live in `.claude/settings.json`.
