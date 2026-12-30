# Data for: Motivation to empathize is not modulated by chronotype and time-of-day alignment

De-identified data from two online studies testing whether people are more willing to empathize when tested at a time of day that matches their chronotype (a "synchrony effect").

**Authors:** Lilian Zimmer, Tom Gordon-Hecker, Shoham Choshen-Hillel, Alex Gileles-Hillel, Anat Perry
**Contact:** Lilian Zimmer, Lilifbu@gmail.com
**Dataset DOI:** see the Zenodo record for this dataset
**Article:** Manuscript in preparation. 

## Files

| File | Study | Rows | Columns | One row is |
|---|---|---|---|---|
| `Data1_public.csv` | Study 1 (within-subjects) | 552 | 142 | one participant in one session |
| `Data2_public.csv` | Study 2 (between-subjects) | 380 | 93 | one participant |

Both files are comma-separated, UTF-8 encoded, with column names in the first row. Empty cells are missing or not applicable.

## Study overview

Participants were UK residents recruited through Prolific. Chronotype was assessed in a separate screening session with the ultra-short Munich Chronotype Questionnaire (µMCTQ). Screening data from people who were not included in the experimental sessions are not part of this dataset.

| | Study 1 | Study 2 |
|---|---|---|
| Design | Each participant tested in the morning and in the evening, about two weeks apart | Each participant tested once, morning or evening |
| Data collection | 21 October to 8 November 2024 | 6 to 16 May 2025 |
| Participants in file | 318 (84 completed session 1 only) | 380 |
| Analytic sample | 234 who completed both sessions (132 Larks, 102 Owls) | 380 (206 Larks, 174 Owls) |
| Preregistration | https://aspredicted.org/f87z-tfkh.pdf | https://aspredicted.org/zd5636.pdf |
| Ethics approval | IRB_2024_157 | IRB_2025_080 |

Ethics approval was given by the Ethics Committee of the Faculty of Social Sciences, The Hebrew University of Jerusalem.

**Study 1 drop-outs.** To reproduce the main Study 1 analyses, keep only participants who have both a `session` 1 row and a `session` 2 row. Participants who completed session 1 only have no values for `gender`, `age` or `ETP_1` to `ETP_4`, because these were collected only in session 2.

## Variables in both files

| Variable | Description |
|---|---|
| `Participant_ID` | Study code (`S1_001` to `S1_318`; `S2_001` to `S2_380`). In Study 1, the same code links a participant's two sessions. |
| `version` | Experimental version; see the coding for each study below |
| `time` | Testing time: `Morning` or `Evening` |
| `Chronotype` | `Larks` (morning-oriented) or `Owls` (evening-oriented) |
| `Sync` | `match` = Larks in the morning or Owls in the evening; `mismatch` = Larks in the evening or Owls in the morning |
| `q1`, `q2`, ... | Empathy Selection task choice on each trial: 1 = Describe, 2 = Feel |
| `q1_d`, `q2_d`, ... | Participant's written sentence when they chose Describe (the child's age and gender) |
| `q1_f`, `q2_f`, ... | Participant's written sentence when they chose Feel (the child's emotional experience) |
| `Feel_choices` | Number of Feel choices in the session (0 to 20). **Main outcome measure.** |
| `gender` | 1 = man, 2 = woman, 3 = other (3 occurs in Study 2 only) |
| `age` | Age in years |
| `Response Status` | Survey completion status (`Completed` in all rows) |
| `Timestamp (mm/dd/yyyy)` | Date and time recorded by the survey platform, month first (UK time, start of the session). Some entries include seconds, and others do not. |
| `Time Taken to Complete (Seconds)` | Time taken to complete the survey |
| `Block Order` | Order in which survey blocks were shown, separated by vertical bars. Available for 98 participants in Study 2. |

Written responses are verbatim and have not been corrected for spelling.

## Variables in Study 1 only (`Data1_public.csv`)

| Variable | Description |
|---|---|
| `session` | 1 = first experimental session, 2 = second |
| `version` | First letter: `A` = morning session first, `B` = evening session first. Second letter: stimulus set used in session 1 (`X` or `Y`). |
| `stimuli_set` | Stimulus set in this session: `X` = `q1` to `q20`, `Y` = `q21` to `q40`. Columns for the other set are empty. |
| `ETP_1` to `ETP_4` | Empathy Time Preference items: 1 = 08:00-10:00, 2 = 11:00-13:00, 3 = 15:00-17:00, 4 = 19:00-21:00, 5 = 22:00-00:00. The scale score is the mean of the four items. One participant has no answer to `ETP_3`.
| `sleep_Len` | Self-reported sleep duration the previous night (hh:mm:ss) |
| `sleep_Sat` | Satisfaction with the previous night's sleep, 1 = very unsatisfied to 5 = very satisfied. One value is missing. |
| `msf_sc` | Chronotype estimate from the µMCTQ: sleep-corrected midpoint of sleep on free days, as clock time (hh:mm:ss) |
| `msf_sc_num` | The same value in decimal hours after midnight |

`gender`, `age` and `ETP_1` to `ETP_4` were collected once and are repeated in both of a participant's rows.

## Variables in Study 2 only (`Data2_public.csv`)

| Variable | Description |
|---|---|
| `version` | First letter: testing time (`M` = morning, `E` = evening). Second letter: chronotype (`L` = Lark, `O` = Owl). |
| `q1` to `q20` | All participants saw the same 20 trials. These are the same images as set `X` in Study 1 |
| `PQ1` to `PQ10` | Empathy for Pain task: rating for each painful image, on a 9-point Self-Assessment Manikin scale |
| `NPQ1`, `NPQ2` | Empathy for Pain task: rating for each non-painful control image, on the same scale |
| `PQ` | Mean of `PQ1` to `PQ10` (empathy-for-pain score) |
| `NPQ` | Mean of `NPQ1` and `NPQ2` |
| `IRI_EC` | Interpersonal Reactivity Index (IRI): Empathic Concern, mean score |
| `IRI_PD` | IRI: Personal Distress, mean score |
| `IRI_PT` | IRI: Perspective Taking, mean score |
| `IRI_FS` | IRI: Fantasy, mean score |
| `IRI_score` | Mean of the four IRI subscale scores |
| `sleep_L` | Self-reported sleep duration the previous night (hh:mm:ss) |
| `sleep_S` | Satisfaction with the previous night's sleep, 1 = very unsatisfied to 5 = very satisfied |

## Data notes

- Prolific IDs were replaced with study codes. Free-text comments about the study were removed to protect participants' privacy.
- The photographs used as stimuli are not included.
- Two sleep durations in Study 1, session 2 are implausible and are left as recorded: `S1_253` (00:00:00) and `S1_291` (22:00:00).
- Version 1.1.0: corrected IRI scores for the 98 Owls tested in the evening. All other values are unchanged.

## License
This dataset is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the data, provided you give appropriate credit by citing the dataset as shown below.

## How to cite

Zimmer, L., Gordon-Hecker, T., Choshen-Hillel, S., Gileles-Hillel, A., & Perry, A. (2026). *Data for: Motivation to empathize is not modulated by chronotype and time-of-day alignment* (Version 1.1.0) [Data set]. Zenodo. The DOI is shown on the Zenodo record for this dataset

## Funding

United States-Israel Binational Science Foundation (BSF) grant 2022114; Israel Science Foundation (ISF) grants 2824/22 and 354/21.
