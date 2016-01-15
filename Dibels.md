The `Dibels` test (aka `Reading on Grade Level`, hereafter referred to `ROGL`) is a reading test that is taken three times per year.

## Data Transformations
This section describes the data transformations that will be performed by `test-forge` that will result in `csv` files that can be easily imported into PowerSchool.

Table headers are the destination fields, 

### Test Results
| Test Date  | Student Id  | Student Number | Grade Level | Composite Score Alpha |
| :---------: |:----------:| :-------------:|:-----------:|:---------------------:|
| Defined in config.json   | ssid | ssid | Grade Level | Composite Score |

### Proficiency
| StudentTestScoreDcid  | Benchmark  |
| :---------: |:----------:|
| getMatchingStudentTestScore(Student Primary ID,School Year,Composite Score,PS.TEST.ID)  | Benchmark |

## ALPHASCORE
`Dibels` test results get sent up in the state reports, so the score must be stored in the `PS.StudentTestScore.ALPHASCORE` field.