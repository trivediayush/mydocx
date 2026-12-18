# Repo Restructure Notes (read this first)

This repo was reorganized after reading the actual content of every PDF, DOCX
and XLSX file (not just filenames). Nothing was deleted — every original file
was moved (`git mv`) and, where the name didn't reflect its content, renamed.

## New top-level layout

- **devops-tech-learning/** — conceptual/reference material for learning DevOps,
  cloud, containers, CI/CD, Terraform, Linux/networking, monitoring,
  FinOps, platform engineering/SRE/AIOps/MLOps, DevSecOps, system design, and
  a few full e-books. Subfoldered by topic.
- **devops-interview-prep/** — material that is explicitly interview-question /
  mock-assessment style (AWS, Kubernetes, Docker/Ansible, Jenkins, Terraform,
  general DevOps, plus two technical assessment quizzes).
- **my-portfolio-projects/signedgate/** — your own SignedGate project runbook.
- **client-work-jashoda-jewellers/** — all Jashoda Jewellers client documents
  and Terraform/CI-CD archives (docs/ and terraform-archives/).
- **other/** — everything not DevOps-related:
  - `exam-prep-non-tech/` — CAT, GMAT, IELTS, SEBI Grade A, banking/finance, math
  - `language-learning/` — Sanskrit, Hindi, Spanish, English vocab/idioms
  - `spirituality-astrology/` — Vedic Jyotish / palmistry material
  - `job-search-and-networking/` — HR contact lists, job platform lists,
    referral templates, DevOps job listings
  - `career-development/` — resume template, general HR interview Qs,
    McKinsey Forward workbook, AI tools list
  - `misc-personal-interest/` — Physics/astrophysics guide
- **sensitive-DO-NOT-SHARE-PUBLICLY/** — see security note below.

## ⚠️ Security note (please act on this)

`recovery-codes.txt`, `hostinger-recovery-codes.txt`,
`proton-recovery-phrase.pdf`, and a salary document (`SLS_CTC`) were already
committed to this repo's git history. I moved them into one clearly-labeled
folder, but **moving a file does not remove it from git history** — anyone
who clones the repo or looks at old commits can still see them, especially if
this repo is public on GitHub. Recommended next steps:
1. Rotate/regenerate those recovery codes and the Proton recovery phrase.
2. If you want them fully gone, scrub them from git history (`git filter-repo`
   or BFG Repo-Cleaner) and force-push — this rewrites history, so coordinate
   if anyone else has cloned the repo.
3. Consider making the repo private if it isn't already.

## Flagged duplicates / near-duplicates (kept, not deleted)

- `other/exam-prep-non-tech/SEBI_Grade_A_IT_Phase1_Paper2_2022_Previous_Year_Paper_v1.pdf`
  and `..._v2_DUPLICATE.pdf` — same previous-year question set from two sources,
  nearly identical content.
- `other/exam-prep-non-tech/SEBI_Grade_A_IT_Course_Guide_IxamBee_v1.pdf` and
  `..._v2_DUPLICATE.pdf` — same "SEBI Grade A IT complete guide" content,
  two re-uploads.
- `other/spirituality-astrology/Sanatan_Vedic_Jyotish_6Month_Syllabus_v1.docx`
  and `..._v2_SIMILAR.docx` — two versions of the same 6-month syllabus
  (different lengths/detail, same subject and structure) — worth comparing
  and keeping only one.
- `devops-tech-learning/aws-cloud/AWS_Architecture_Patterns_111_Designs_2026_DOCX.docx`
  and the PDF counterpart `AWS_Architecture_Patterns_111_Designs_2026_PDF.pdf` —
  same 111-pattern guide, two file formats.
- `devops-tech-learning/aws-cloud/AWS_Complete_Services_Glossary_Reference.pdf`
  and `AWS_Services_Master_Reference_2026.pdf` — overlapping AWS service
  glossaries from different sources; worth a skim to see if one supersedes
  the other.
- `devops-tech-learning/general-devops/DevOps_Complete_QA_Notes_222pg.pdf` and
  `devops-interview-prep/general-devops/DevOps_Interview_Questions_v2.pdf` —
  open with the same Q&A ("What is DevOps?", "Why do we need DevOps?") in
  near-identical wording; the 222-page one appears to be an expanded version.
- `other/language-learning/IELTS_Vocabulary_Dictionary_DOCX.docx` and
  `IELTS_Vocabulary_Dictionary_XLSX.xlsx` — same word list in two formats.
- Several `devops-interview-prep/` files (DevOps_Interview_Questions_v1 through
  v4, plus the "160plus_by_topic" and "DynamicSystem_Training" ones) cover
  overlapping core DevOps Q&A (What is DevOps / CI vs CD / etc.) gathered
  from different sources — kept separate since each also has unique content,
  but worth consolidating if you want a single master file.
