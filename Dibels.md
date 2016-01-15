## Dibels
* The `Dibels` test (aka `Reading on Grade Level`, hereafter referred to as `ROGL`) is a reading test that is taken three times per year. These three tests are split into three different tests in PowerSchool: `ROGL - Begin Year`, `ROGL - Mid Year` and `ROGL - End Year`.
* Dibels files are generally grouped in the same way PowerSchool groups the tests.
* Since we can't be sure of which test a source text file refers to, we have to use `detector.js` to detect whether the source text file is a `Dibels` file or something else (like a `SAGE` file). 
* If `detector.js` determines the source file is a `Dibels` file, as a courtesy to the user, we'll ask them which PowerSchool `ROGL` test they're generating data for: `Begin Year`, `Mid Year` or `End Year`. The test name that is chosen will be used as part of the test data output file name to make it clear which PowerSchool test the output file is intended for.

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
| `getMatchingStudentTestScore(Student Primary ID,School Year,Composite Score,PS.TEST.ID)` -> studentTestScoreDcid | Benchmark |

## ALPHASCORE
`Dibels` test results get sent up in the state reports, so the score must be stored in the `PS.StudentTestScore.ALPHASCORE` field.