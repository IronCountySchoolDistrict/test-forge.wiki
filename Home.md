**Test Forge** is an interactive command-line tool that generates csv files from state testing results data that can be imported into PowerSchool using Quick Import or Data Import Manager. 

## Resources
* [Data Sources](https://github.com/IronCountySchoolDistrict/test-forge/wiki/Data-Sources)
* [End of Levels](https://github.com/IronCountySchoolDistrict/test-forge/wiki/End-of-Levels)
* [Dibels](https://github.com/IronCountySchoolDistrict/test-forge/wiki/Dibels)
* [Other tests](https://github.com/IronCountySchoolDistrict/test-forge/wiki/Other-tests)

### RxJS and Gustav
Test Forge uses [RxJS](https://github.com/Reactive-Extensions/RxJS) to create a collection of Observables and operations, and also uses [gustav](https://github.com/SomeKittens/gustav) to organize those streams into a clean workflow.

## Installation
1. Install [NodeJS](https://nodejs.org/en/download/)
2. Install [Oracle Instant Client](http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html) by following [this guide](https://github.com/oracle/node-oracledb/blob/master/INSTALL.md#-531-install-instant-client-in-opt)
3. Install Test Forge using `npm`
```
npm install -g test-forge
```

