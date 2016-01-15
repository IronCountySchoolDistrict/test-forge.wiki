# CRT and SAGE
* CRT and SAGE are both EOL (End of Levels) tests, so we'll file both tests' results within the same grouping of tests -- namely, the tests that follow the pattern: `EOL - ${testType}` where `testType` is the type of EOL test (eg., `EOL - 5th Grade Science` or `EOL - Algebra I`). 
* Note that at the time of this writing, the `SAGE` tests are on their way out and will be replaced at some point by a new EOL test. The replacement EOL test will also be saved in the test records that match the pattern `EOL - ${testType}`.
* `CRT` and `SAGE` test data will not be sent up in the state report, so the test scores can be saved in the `StudentTestScore` field that makes the most sense (`NUMSCORE` vs `PERCENTSCORE` vs `ALPHASCORE`).
* EOL test results are generally grouped by the EOL test name (eg., `CRT`, `SAGE`, etc). However, PowerSchool groups them by individual test type (eg., `EOL - Algebra I`, etc), so the data source to destination map can be considered 1-to-Many (One data source to many output csv files -- one for each "individual test type")
* Because the `CRT` data source was a separate database, we can be sure of which PowerSchool tests it refers to: EOL. However, since `SAGE`'s data source is a text file, we have to use `detector.js` to determine if the source text file is a `SAGE` file or something else (like a `Dibels` file). If `detector.js` determines it is a `SAGE` test, assume that any data found within it could correspond to any of the PowerSchool `test` matching the pattern `EOL - ${testType}`.

## Data Transformations
This section describes the data transformations that will be performed by `test-forge` that will result in `csv` files that can be easily imported into PowerSchool.

Table headers are the destination fields, the second row is the source data or a transformation done on the source data.

### Test Results
| Test Date  | Student Id  | Student Number | Grade Level | Composite Score Alpha |
| :---------: |:----------:| :-------------:|:-----------:|:---------------------:|
| `${school_year}` -> May 01, `${school_year}` | `ssid` -> `studentId` | `ssid` -> `studentId` | Grade Level | Composite Score |

### Proficiency
**getMatchingStudentTestScore** assumes that only one `PS.STUDENTTESTSCORE` record can be present for a given `Student Primary ID (PS.StudentNumber)`, `School Year`, `Composite Score`, and `PS.TEST.ID`. If a student takes the same test (

| StudentTestScoreDcid  | Benchmark  |
| :---------: |:----------:|
| `getMatchingStudentTestScore(Student Primary ID,School Year,Composite Score,PS.TEST.ID)` | Benchmark |

## Math Tests
* `CRT` tests had Pre-Algebra, Algebra and Geometry test types, but when we switched `SAGE`, those test types were replaced with Secondary Math I, II, and III. These test types will be filed as separate tests in the database, in part because the curriculum for each `CRT` math is not the same as the `SAGE` math tests. For example, there will be a `EOL - Algebra I` test with `CRT` results, _and_ a `EOL - Secondary Math I` test with `SAGE` results.

## Validation
* When EOL tests were changed from `CRT` TO `SAGE`, students who started taking `CRT` EOL tests were kept on that track for the remainder of the Pre-Algebra, Algebra, Geometry testing track. So, there may be some students who took `CRT` tests after `SAGE` tests started being taken and should not be considered as invalid data.