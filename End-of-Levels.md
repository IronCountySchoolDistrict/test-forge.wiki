# CRT and SAGE
* CRT and SAGE are both EOL (End of Levels) tests, so we'll file both tests' results within the same grouping of tests -- namely, the tests that follow the pattern: `EOL - ${testType}` where `testType` is the type of EOL test (eg., `EOL - 5th Grade Science` or `EOL - Algebra I`). 
* Note that at the time of this writing, the `SAGE` tests are on their way out and will be replaced at some point by a new EOL test. The replacement EOL test will also be saved in the test records that match the pattern `EOL - ${testType}`.
* `CRT` and `SAGE` test data will not be sent up in the state report, so the test scores can be saved in the `StudentTestScore` field that makes the most sense (`NUMSCORE` vs `PERCENTSCORE` vs `ALPHASCORE`).

## Math Tests
* `CRT` tests had Pre-Algebra, Algebra and Geometry test types, but when we switched `SAGE`, those test types were replaced with Secondary Math I, II, and III. These test types will be filed as separate tests in the database, in part because the curriculum for each `CRT` math is not the same as the `SAGE` math tests. For example, there will be a `EOL - Algebra I` test with `CRT` results, _and_ a `EOL - Secondary Math I` test with `SAGE` results.

## Validation
* When EOL tests were changed from `CRT` TO `SAGE`, students who started taking `CRT` EOL tests were kept on that track for the remainder of the Pre-Algebra, Algebra, Geometry testing track. So, there may be some students who took `CRT` tests after `SAGE` tests started being taken and should not be considered as invalid data.