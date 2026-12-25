# OSINT Digital Footprint Investigation

A practice OSINT report on **Nova Quill**, a fictional persona. No real person was investigated.

## File

- `OSINT_Report_Nova_Quill.pdf`: the full report

## Objective

Show how public information can expose a person, rate each risk and recommend fixes.

## Method

1. Define Google search operators (`"exact phrase"`, `site:`, `filetype:`, `intitle:`)
2. Review an example breach result
3. Review an example public profile and username reuse
4. Read EXIF metadata from a generated test photo
5. Rate each finding and give a fix

## Findings

| ID | Exposure | Risk |
|----|----------|------|
| F1 | Phone and address in a public CV | High |
| F2 | Email and password hash in a breach | High |
| F3 | Location data in a photo | High |
| F4 | Birthday, employer and work email | Medium |
| F5 | Daily routine posted publicly | Medium |
| F6 | Reused username | Low |

## Data and limitations

The persona, search results, profile and breach data are fictional. No live searches on the persona or breach lookups were run. The EXIF values come from a test file created for this exercise. Background research uses Google and CISA guidance.

## Ethics

Only investigate yourself, a fictional target, or someone who has given consent.
