# Supplementary Material: ResearchVerse User Evaluation Dataset

This repository provides the supplementary survey dataset for the paper *A Formative Evaluation of a Role-Adaptive, AI-Assisted Platform for Academic Research Lifecycle Management* by the [Hydroinformatics Lab (HI Lab) at Tulane University](https://hydroinformatics.tulane.edu/). The paper presents the multi-tenant architecture and formative user evaluation of ResearchVerse, a role-adaptive, AI-assisted web platform for academic research lifecycle management. This repository holds the de-identified participant survey responses and verbatim survey questions used to compute the empirical results in the paper. It does not contain the ResearchVerse platform source code.

## Contents

| File | What it holds |
|---|---|
| `researchverse_survey_deidentified.csv` | De-identified Qualtrics survey responses for the `N = 30` retained participants (`P01` to `P30`) analyzed in the paper. Row 1 lists column identifiers, Row 2 contains the full verbatim Qualtrics question text, and Rows 3 to 32 contain participant responses. |

## Study overview and screening

Participants were recruited on Prolific and completed the evaluation instrument in Qualtrics after watching two silent, captioned 1080p walkthrough videos demonstrating the Lab Director and Lead Member workspace (2 min 14 s) and the Lab Member workspace (42 s; combined runtime 176 s).

- **Prolific prescreening filters:** `Current Country of Residence` set to `United States`, combined with at least one research employment filter: `Current Job Role` (`Adjunct Faculty / Lecturer - College (University)`, `Lecturer / Professor - College (University)`, `University Lecturer / Professor`, `Research Scientist (STEM)`, `Research Scientist (non-STEM)`, `Postdoctoral Researcher`, or `Research Assistant`), `Industry` (`Research laboratories`), or `Industry Role` (`Researcher`).
- **Screening and retention:** Out of 31 completed submissions, 1 respondent failed the four-option video comprehension check (`Q_Attention_Check`) and was excluded during pre-specified screening, leaving `N = 30` valid participants (96.8% retention; median duration 9.0 min, range 4.0 to 35.3 min). Two retained respondents (`P04` and `P27`) checked only the first video confirmation box before passing the comprehension check; restricting analysis to the 28 respondents who checked both boxes yields virtually identical construct means.

## Mapping to the paper

| In the paper | Columns in `researchverse_survey_deidentified.csv` |
|---|---|
| Section 4.1 and Figure 5 (cohort demographics and baseline tool usage) | `Duration (in seconds)`, `Q_Watch_Confirm`, `Q_Attention_Check`, `Q_Field`, `Q_Field_9_TEXT`, `Q_Role`, `Q_Role_8_TEXT`, `Q_ToolFreq` |
| Sections 4.2 to 4.5 and Table 5 (construct and item statistics, Cronbach's alpha) | `Q_SUS_1` to `Q_SUS_10`, `Q_TAM_1` to `Q_TAM_5`, `Q_AI_Eval_1` to `Q_AI_Eval_7`, `Q_Viz_Eval_1` to `Q_Viz_Eval_5`, `Q_UI_Role_1` to `Q_UI_Role_3` |
| Figure 6 (item-level agreement rates across Blocks 3 to 6) | `Q_TAM_1` to `Q_TAM_5`, `Q_AI_Eval_1` to `Q_AI_Eval_7`, `Q_Viz_Eval_1` to `Q_Viz_Eval_5`, `Q_UI_Role_1` to `Q_UI_Role_3` |
| Section 4.5 and Figure 7 (ranked adoption barriers) | `Q_Barriers`, `Q_Barriers_7_TEXT` |
| Section 4.6 and Table 6 (inductive thematic coding and prior comparable tools) | `Q_Most_Useful`, `Q_Improvements`, `Q_AI_Concerns`, `Q_AI_Concerns_1_TEXT`, `Q_Comparable`, `Q_Comparable_1_TEXT` |
| Appendix A and Table A1 (verbatim survey prompts and options) | Row 2 of `researchverse_survey_deidentified.csv` |

## Column guide: `researchverse_survey_deidentified.csv`

Row 2 of the CSV contains the exact prompt shown to participants in Qualtrics for every column.

| Column(s) | Meaning |
|---|---|
| `Participant_ID` | Sequential anonymized identifier (`P01` to `P30`) matching quote labels in Table 6 |
| `Duration (in seconds)` | Total Qualtrics survey completion time in seconds |
| `Q_Watch_Confirm` | Multi-select confirmation of watching Video 1 and Video 2 |
| `Q_Attention_Check` | Four-option video feature comprehension check |
| `Q_Field`, `Q_Field_9_TEXT` | Primary field(s) of expertise or study (multi-select) and optional `Other` text |
| `Q_Role`, `Q_Role_8_TEXT` | Current academic or professional role (single choice) and optional `Other` text |
| `Q_ToolFreq` | Baseline frequency of using digital platforms or AI-assisted tools for research or academic work |
| `Q_SUS_1` to `Q_SUS_10` | Block 2: 10-item Adapted System Usability Scale (5-point Likert; odd items positive, even items reverse-scored) |
| `Q_TAM_1` to `Q_TAM_5` | Block 3: 5-item Technology Acceptance Model block (5-point Likert) |
| `Q_AI_Eval_1` to `Q_AI_Eval_7` | Block 4: 7-item AI-Enabled Features block covering utility, clarity, distinction, reliance comfort, oversight, and verification (5-point Likert) |
| `Q_Viz_Eval_1` to `Q_Viz_Eval_5` | Block 5: 5-item Visualizations and Progress Tracking block (5-point Likert) |
| `Q_UI_Role_1` to `Q_UI_Role_3` | Block 6: 3 standalone Interface Design and Role Adaptation items (5-point Likert) |
| `Q_Barriers`, `Q_Barriers_7_TEXT` | Block 6: multi-select perceived adoption barriers checklist and optional `Other` text |
| `Q_Most_Useful`, `Q_Improvements` | Block 7: open-ended feedback on most valuable features, confusing elements, and priority improvements |
| `Q_AI_Concerns`, `Q_AI_Concerns_1_TEXT` | Block 7: whether any UI elements or AI outputs appeared unclear or concerning, with optional explanation |
| `Q_Comparable`, `Q_Comparable_1_TEXT` | Block 7: prior experience with comparable lab or research management tools, with optional tool list |

### Scoring notes

- **Likert scale encoding:** All 5-point Likert items are stored as choice text and mapped for analysis as `Strongly Disagree = 1`, `Disagree = 2`, `Neutral = 3`, `Agree = 4`, and `Strongly Agree = 5`. Agreement rates combine `Agree` and `Strongly Agree`; disagreement rates combine `Disagree` and `Strongly Disagree`.
- **Adapted SUS (0 to 100 scale):** Computed as `2.5 * [sum(odd items - 1) + sum(5 - even items)]` across the `n = 28` participants who completed all 10 items (`P09` omitted `Q_SUS_3` and `P29` omitted `Q_SUS_9`).
- **Missing responses:** Blank cells indicate skipped optional items (`Q_AI_Eval_4` for `P05`, `Q_AI_Eval_5` for `P30`, and `Q_UI_Role_1` for `P19`). Item-level means and percentages use all available responses for that item, multi-item composite means average each participant's answered items (`n = 30`), and Cronbach's alpha uses complete cases for each scale (`n = 28` for Blocks 2 and 4; `n = 30` for Blocks 3 and 5). Block 6 items are conceptually distinct and are reported individually without a block composite or alpha.

## Not included

- The single excluded submission that failed `Q_Attention_Check` is not included in `researchverse_survey_deidentified.csv`.
- Platform source code, private laboratory schemas, and walkthrough video files are not included in this repository.

## Ethics and privacy

This evaluation was reviewed and granted an exempt determination by the Tulane University Social-Behavioral Institutional Review Board (Protocol #2026-1368). The survey collected no names, Prolific IDs, or other direct personal identifiers.

## Citation

If you use this dataset, please cite the paper: *A Formative Evaluation of a Role-Adaptive, AI-Assisted Platform for Academic Research Lifecycle Management* (manuscript under review), Hydroinformatics Lab (HI Lab), Tulane University.
