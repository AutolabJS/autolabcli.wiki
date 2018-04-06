This page details the steps to run the unit / integration / functional tests on Autolabcli. The instructions also include steps required to upload the code coverage to different websites.

* To run unit tests-
```
> npm run unit
```
* To upload unit test coverage report-
```
> CODECOV_TOKEN=<token> npm run post-unit
```

* To run integration tests coverage-
```
> npm run integration
```
* To upload integration test coverage report-
```
> CODECOV_TOKEN=<token> npm run post-integration
```
* To run feature tests coverage-
```
> npm run feature
```
* To upload unit test coverage report-
```
> CODECOV_TOKEN=<token> npm run post-feature
```
### Note
* CODECOV_TOKEN is required only when you are running the coverage report commands in the local environment.
* Feature tests and its coverage report commands must be manually run.