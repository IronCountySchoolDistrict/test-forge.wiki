## Dibels
*The `Dibels` test (aka `Reading on Grade Level`, hereafter referred to as `ROGL`) is a reading test that is taken three times per year. These three tests are split into three different tests in PowerSchool: `ROGL - Begin Year`, `ROGL - Mid Year` and `ROGL - End Year`.

*Dibels files are generally grouped in the same way PowerSchool groups the tests.

## Data Transformations
This section describes the data transformations that will be performed by `test-forge` that will result in `csv` files that can be easily imported into PowerSchool.

Table headers are the destination fields, the second row is the source data or a transformation done on the source data.

### Test Results
| Test Date  | Student Id  | Student Number | Grade Level | Composite Score Alpha |
| :---------: |:----------:| :-------------:|:-----------:|:---------------------:|
| Defined in config.json   | `Student Primary ID` -> `PS.STUDENTS.ID` | `Student Primary ID` | Grade Level | Composite Score |

### Proficiency
**getMatchingStudentTestScore** assumes that only one `PS.STUDENTTESTSCORE` record can be present for a given `Student Primary ID (PS.StudentNumber)`, `School Year`, `Composite Score`, and `PS.TEST.ID`.

| StudentTestScoreDcid  | Benchmark  |
| :---------: |:----------:|
| `getMatchingStudentTestScore(Student Primary ID,School Year,Composite Score,PS.TEST.ID)` | Benchmark |

## ALPHASCORE
`Dibels` test results get sent up in the state reports, so the score must be stored in the `PS.StudentTestScore.ALPHASCORE` field.